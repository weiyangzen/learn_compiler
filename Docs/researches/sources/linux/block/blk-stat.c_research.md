# Research: sources/linux/block/blk-stat.c

## Purpose
Implements queue-level request-latency statistics collection. It lets block code attach periodic callbacks that bucket request completion latencies, accumulate per-CPU samples, and periodically fold those samples into aggregate statistics.

## Important APIs/data structures
Defines internal `struct blk_queue_stats` with a callback list, lock, and accounting reference count. Exported helpers include `blk_rq_stat_init()`, `blk_rq_stat_sum()`, `blk_rq_stat_add()`, `blk_stat_add()`, `blk_stat_alloc_callback()`, `blk_stat_add_callback()`, `blk_stat_remove_callback()`, `blk_stat_free_callback()`, `blk_stat_enable_accounting()`, `blk_stat_disable_accounting()`, `blk_alloc_queue_stats()`, and `blk_free_queue_stats()`. Callback state is held in `struct blk_stat_callback` from the header.

## Control flow
Request completion paths call `blk_stat_add()` with the current time; it computes request latency from `rq->io_start_time_ns`, walks the queue's RCU-protected callback list, chooses a bucket through each callback's `bucket_fn`, and updates the per-CPU stats bucket. `blk_stat_timer_fn()` is the periodic flush point: it clears aggregate buckets, folds all online CPUs' per-CPU buckets into the shared `cb->stat` array with `blk_rq_stat_sum()`, resets the per-CPU buckets, and invokes the user callback `timer_fn`. Registration initializes all per-CPU buckets and appends the callback under `q->stats->lock`, setting `QUEUE_FLAG_STATS`; removal deletes the callback, possibly clears the queue flag, and synchronously stops the timer; freeing happens through RCU to protect concurrent readers. Separate accounting enable/disable helpers manage the queue-wide stats flag even when no callbacks are attached.

## Dependencies
Depends on kernel list/RCU/timer infrastructure, request timing fields from blk-mq, and internal block helpers from `blk.h` / `blk-mq.h`.

## Integration points
Blk-mq completion accounting calls into `blk_stat_add()` when requests carry `RQF_STATS`. Latency policies and monitoring features can allocate `blk_stat_callback` objects and attach them to `request_queue->stats`. The queue-wide `QUEUE_FLAG_STATS` also influences request-start behavior in blk-mq.

## Risks
The design depends on per-CPU accumulation plus timer-based folding, so mismanaging activation or removal can produce stale metrics or race with completion paths. Overflow is partially guarded in `blk_rq_stat_sum()`, but long-running/high-volume workloads still depend on callers consuming stats at sensible intervals. The callback contract requires bucket functions and timer functions that tolerate concurrent device activity and queue teardown.

## Test/build signals
Build signals are straightforward core-block linkage and exported accounting helpers. Runtime confidence comes from features that rely on latency stats, including any rq-qos policy or monitoring code that registers callbacks and sees sensible bucket distributions without crashes during queue teardown.
