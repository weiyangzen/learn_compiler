# Research: sources/linux/tools/perf/util/ordered-events.h

## Purpose
`ordered-events.h` declares the timestamp-ordered event buffering API used by perf session processing.

## Important APIs/data structures
`struct ordered_event` stores a perf event pointer, timestamp, file offset/path metadata, and list node. `enum oe_flush` defines flush policies: none, final, round, half, top, and explicit time. `ordered_events__deliver_t` is the callback type. `struct ordered_events_buffer` stores batches of `ordered_event` nodes. `struct ordered_events` holds event/cache/free lists, allocation state, timestamp cursors, counters, callback data, and copy-on-queue behavior. Inline setters adjust allocation limit and copy mode.

## Control flow
Callers initialize an `ordered_events`, queue events with timestamps, flush by policy or timestamp, and free/reinitialize at the end. Delivery is callback-driven and receives each buffered `ordered_event`.

## Dependencies
The header uses Linux types and list primitives, and forward-declares `perf_sample` while relying on `union perf_event` from included perf contexts.

## Integration points
This API fits between perf data readers and higher-level event processors that require monotonic timestamp delivery.

## Risks
The queue owns `ordered_event` nodes but may or may not own the underlying `union perf_event` depending on copy-on-queue. Allocation limits are byte-oriented and affect queueing semantics through forced flushes.

## Test/build signals
Compilation confirms callback signatures. Runtime tests should verify flush ordering, memory limit handling, first timestamp reporting, copy-on-queue ownership, and reinitialization behavior.
