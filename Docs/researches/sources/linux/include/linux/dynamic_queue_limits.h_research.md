# Research: sources/linux/include/linux/dynamic_queue_limits.h

## Purpose
This header defines Dynamic Queue Limits, a producer/consumer queue feedback mechanism that adjusts queue depth to prevent starvation while minimizing queued objects.

## Important APIs/data structures
- `struct dql` stores enqueue-path counters, completion-path counters, current/min/max limits, slack tracking, stall history, and stall statistics.
- `DQL_HIST_LEN`, `DQL_HIST_ENT()`, `DQL_MAX_OBJECT`, and `DQL_MAX_LIMIT` define history and bounds.
- `dql_queue_stall()` records jiffy-based queue stall history.
- `dql_queued()` records newly queued objects and optionally records stall history.
- `dql_avail()` returns available queue slots relative to the adjusted limit.
- `dql_completed()`, `dql_reset()`, and `dql_init()` are implemented externally.

## Control flow
Callers check `dql_avail()`, enqueue work, call `dql_queued()` with the queued count, then later call `dql_completed()` as completions retire objects. The completion function recalculates limits based on observed slack. If stall tracking is enabled, enqueue records timestamps in a ring bitmap.

## Dependencies
The header is kernel-only and depends on bit operations, jiffies, barriers, `READ_ONCE`/`WRITE_ONCE`, cacheline alignment, and bug/warn helpers.

## Integration points
DQL is commonly used by network or hardware queues that need adaptive software queue limits around delayed completions.

## Risks
The header explicitly does not provide locking; callers must serialize enqueue and completion paths appropriately. Passing counts above `DQL_MAX_OBJECT` is warned and ignored. Stall history uses jiffy bitmaps and memory barriers, so misuse can make statistics inaccurate.

## Test/build signals
Build coverage comes from queue users and the DQL implementation. Runtime signals include stable queue limits, reduced starvation, accurate completion accounting, and sane stall statistics after `dql_init()`/`dql_reset()`.
