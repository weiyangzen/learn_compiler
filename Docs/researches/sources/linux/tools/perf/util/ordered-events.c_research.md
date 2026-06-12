# Research: sources/linux/tools/perf/util/ordered-events.c

## Purpose
`ordered-events.c` buffers perf events by timestamp and delivers them in time order. It is used when input order may not match event timestamp order and consumers need controlled flushing.

## Important APIs/data structures
Public functions include `ordered_events__init`, `ordered_events__queue`, `ordered_events__delete`, `ordered_events__flush`, `ordered_events__flush_time`, `ordered_events__first_time`, `ordered_events__free`, and `ordered_events__reinit`. `struct ordered_events` owns ordered, cache, and allocation-buffer lists; the delivery callback; allocation limits; timestamp cursors; and statistics.

## Control flow
`ordered_events__queue` validates timestamps, notes events older than the last flush, allocates or reuses an `ordered_event`, optionally duplicates the raw perf event, and inserts it into a timestamp-sorted list near the last queued event. If allocation hits the configured limit, it flushes half the current time range and retries. `ordered_events__flush` chooses a flush limit based on mode (`FINAL`, `HALF`, `TOP`, `TIME`, `ROUND`), and `do_flush` delivers events up to that limit, moving nodes to the cache.

## Dependencies
It depends on Linux lists, perf session cancellation state, debug macros, UI progress reporting, allocation helpers, and `union perf_event` definitions from surrounding perf headers.

## Integration points
Perf session processing can configure a delivery callback that consumes ordered events. The optional copy-on-queue mode lets callers queue events whose original storage will not remain valid.

## Risks
Timestamp ordering depends on correct insertion around `oe->last`; edge cases around duplicate timestamps and flush limits can change delivery order. Allocation accounting combines event copies and buffer blocks, so copy-on-queue must free duplicates consistently. `ordered_events__reinit` preserves the callback but currently passes `oe->data` after zeroing, which is a point to inspect if behavior changes.

## Test/build signals
Tests should queue out-of-order and duplicate-timestamp events, exercise each flush mode, set low allocation limits, enable copy-on-queue, and verify ordered delivery plus no leaks under final free.
