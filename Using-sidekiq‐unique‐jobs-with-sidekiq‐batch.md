When using `sidekiq-unique-jobs` together with `sidekiq-batch`, it’s important to configure the **client middleware** order correctly.

If the middlewares are added in the wrong sequence, `sidekiq-batch` may receive _JIDs for jobs that were never actually enqueued_ due to uniqueness constraints — leading to incorrect batch counts.

# Why this happens

`sidekiq-unique-jobs` can prevent a job from being enqueued when a uniqueness rule is violated (e.g., `unique: :until_and_while_executing`).

If `sidekiq-batch` wraps job pushes _before_ uniqueness filtering occurs, the batch will still collect those JIDs even though the jobs were discarded.

To avoid this, ensure that `Sidekiq::Batch::Middleware::ClientMiddleware` runs **after** `SidekiqUniqueJobs::Client::Middleware`.

# Incorrect behavior (middleware order not adjusted)

```ruby
class MyWorker
  include Sidekiq::Worker
  sidekiq_options unique: :until_and_while_executing

  def perform
  end
end

batch = Sidekiq::Batch.new
jids = batch.jobs { 3.times.map { MyWorker.perform_async } }

jids.length
# => 3 (incorrect — only one job should be enqueued)
```

Even though only one job is allowed, the batch receives three JIDs.

# Correct configuration

Add the proper ordering inside `config/initializers/sidekiq.rb`:

```ruby
Sidekiq.client_middleware do |chain|
  chain.insert_after SidekiqUniqueJobs::Client::Middleware,
                     Sidekiq::Batch::Middleware::ClientMiddleware
end
```

This ensures that `sidekiq-unique-jobs` filters out duplicates **before** `sidekiq-batch` registers the job in the batch.

# Correct behavior after fixing middleware order

```ruby
class MyWorker
  include Sidekiq::Worker
  sidekiq_options unique: :until_and_while_executing

  def perform
  end
end

batch = Sidekiq::Batch.new
jids = batch.jobs { 3.times.map { MyWorker.perform_async } }

jids.length
# => 1 (correct)
```

Now the batch receives only the JID of the job that was actually enqueued.