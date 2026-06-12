# Research: sources/linux/drivers/md/dm-vdo/funnel-queue.h

## Purpose
`funnel-queue.h` declares and partially implements a multi-producer, single-consumer queue whose enqueue path is small enough to inline into performance-sensitive producers.

## Important APIs/Data Structures
- `struct funnel_queue_entry` is the embedded link each caller-owned item must contain.
- `struct funnel_queue` exposes `newest`, `oldest`, and `stub` so `vdo_funnel_queue_put()` can inline the producer operation.
- `vdo_funnel_queue_put()` atomically appends an entry with `xchg()` and then links the previous tail to the new entry.
- Declarations cover allocation, free, poll, empty, and idle checks.

## Control Flow
Producers initialize `entry->next` to null, atomically exchange the queue's `newest` pointer, and publish the new link through `previous->next`. The consumer-side functions declared here are implemented in `funnel-queue.c` and rely on the stub invariant that `newest` and `oldest` are never null.

## Dependencies
The header uses Linux atomic/cache primitives and local status conventions through implementation dependencies. It relies on `xchg()`, `READ_ONCE()`, `WRITE_ONCE()`, and memory-barrier behavior documented in comments.

## Integration Points
Any queue client embeds the link at a consistent offset in every queued object. VDO workqueues embed it in completions; UDS request queues embed it in requests. Waiting/signaling is intentionally external, usually via wait queues or event counts.

## Risks
- The structure is exposed for inlining but must be treated as opaque by clients; direct manipulation can break invariants.
- Every queued item type on a queue must place `funnel_queue_entry` at a consistent offset or container conversion will be wrong.
- The enqueue algorithm is not fully lock-free under producer preemption, so consumers must handle transient null polls.

## Test/Build Signals
Tests should verify producer append ordering under concurrency, single-consumer dequeue behavior, and compatibility with callers' embedded-link offsets. Build signals include no direct client writes to queue internals except through `vdo_funnel_queue_put()`.
