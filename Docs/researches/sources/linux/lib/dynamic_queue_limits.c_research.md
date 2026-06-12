# Research: sources/linux/lib/dynamic_queue_limits.c

## Purpose

`dynamic_queue_limits.c` maintains adaptive queue limits for producer/completion queues, primarily so network transmit paths can keep enough work queued for throughput without accumulating excessive latency.

## Important APIs and Data Structures

- `struct dql` is the caller-owned state object from `linux/dynamic_queue_limits.h`.
- `dql_init()` sets bounds, hold time, stall threshold defaults, and calls reset.
- `dql_reset()` clears dynamic counters, slack tracking, and stall history.
- `dql_completed()` records completed objects and recalculates `limit` and `adj_limit`.
- `dql_check_stall()` inspects the history bitmap and records stall statistics.

## Control Flow

Completions read `num_queued` and `stall_thrs`, validate that completed work does not exceed queued work, then compute in-progress work, previous interval state, and over-limit values. If the queue was starved, the limit grows by completed work plus previous over-limit. If the queue stayed busy, slack is accumulated and periodically subtracted after `slack_hold_time`. The result is clamped to `min_limit` and `max_limit`, published through `limit` and `adj_limit`, and previous interval counters are updated. Stall detection then scans a time-indexed history bitmap to detect a long interval without completions after work was queued.

## Dependencies

The implementation uses jiffies/time comparison helpers, `struct dql` fields and constants, bit operations, memory barriers paired with queue-side history updates, `clamp()`, `memset()`, exports, and the `trace_dql_stall_detected` tracepoint.

## Integration Points

Callers initialize a `struct dql`, use queue-side helpers from the header when enqueueing, and call `dql_completed()` from completion processing. Network drivers and queueing code can tune minimum, maximum, hold time, and stall threshold fields around this core logic.

## Risks

Counter arithmetic assumes the caller serializes or otherwise respects the documented queue/completion ownership model. `BUG_ON()` fires if completions exceed queued work. Stall detection depends on history updates and memory ordering from queue-side code outside this file. Very small or disabled thresholds skip stall detection.

## Test and Build Signals

Build requires dynamic queue limit headers and the NAPI trace event definition. Behavioral signals include limit growth after starvation, limit shrink after sustained slack, clamping at configured bounds, reset clearing history and counters, and trace output plus `stall_cnt`/`stall_max` changes when stall thresholds are exceeded.
