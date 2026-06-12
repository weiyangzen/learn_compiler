# Research: sources/linux/block/blk-stat.h

## Purpose
Declares the block request statistics callback API used to gather time-windowed latency samples from a request queue.

## Important APIs/data structures
The central data structure is `struct blk_stat_callback`, which contains an RCU list node, timer, per-CPU stats buckets, bucketing callback, aggregate stat array, timer callback, private data pointer, and RCU head for deferred free. Important APIs are `blk_stat_alloc_callback()`, `blk_stat_add_callback()`, `blk_stat_remove_callback()`, `blk_stat_free_callback()`, `blk_stat_add()`, `blk_stat_enable_accounting()`, and `blk_stat_disable_accounting()`. Inline state helpers include `blk_stat_is_active()`, `blk_stat_activate_nsecs()`, `blk_stat_deactivate()`, and `blk_stat_activate_msecs()`.

## Control flow
The header describes a timer-window model: while a callback's timer is active, request completions contribute latency samples into per-CPU buckets. When the timer expires, the implementation folds those per-CPU buckets into the shared `stat` array and calls the callback's `timer_fn`. The inline activation helpers simply schedule or cancel the timer; active-state detection is based on `timer_pending()`.

## Dependencies
Includes block core, timing, RCU, and timer headers. It depends on `struct request`, `struct request_queue`, and `struct blk_rq_stat` definitions from the block layer.

## Integration points
Consumed by blk-mq completion accounting and by any block policy or monitoring subsystem that wants periodic queue-latency summaries. It is the public internal contract that `blk-stat.c` implements.

## Risks
The API is low-level: callers must remove a callback before freeing it and must keep bucketing/timer functions valid for the callback's lifetime. Misusing activation windows or bucket counts can waste memory or create misleading statistics. Because `blk_stat_is_active()` is timer-based, callers should not confuse "allocated" with "currently collecting."

## Test/build signals
Build signals come from successful compilation of the block core and any feature that allocates stats callbacks. Runtime validation is indirect: latency-driven policies and telemetry should see callbacks fire on schedule and stop cleanly when deactivated or removed.
