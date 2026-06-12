# Research: sources/linux/include/drm/spsc_queue.h

## Purpose
Implements a small lockless single-producer/single-consumer queue used by DRM scheduling-style code paths that need low-overhead node handoff.

## Important APIs/Data Structures
`struct spsc_node` carries a `next` pointer. `struct spsc_queue` tracks consumer `head`, atomic producer `tail`, and `job_count`. Inline APIs initialize, push, pop, and inspect emptiness/count using atomic pointer exchange and memory barriers.

## Control Flow
Initialization creates a stub node. The producer appends by exchanging the tail and publishing `next`; the consumer pops from `head`, waits for `next` if it observes the producer in the middle of publication, then decrements the job count.

## Dependencies
Depends on atomic operations, preemption helpers, `READ_ONCE`, and memory barriers from Linux headers.

## Integration Points
Integrates with DRM components that need SPSC work queues without a lock. Nodes are embedded by users and ownership transfers through push/pop.

## Risks
Correctness requires exactly one producer and one consumer. Node lifetime must outlive queue linkage, and memory barriers are essential around `next` publication.

## Test/Build Signals
Build signals are inline compilation. Runtime signals include stable job counts, no consumer stalls waiting for `next`, and no lost nodes under SPSC stress tests.
