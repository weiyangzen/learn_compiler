# Research: sources/gcc/libstdc++-v3/include/parallel/queue.h

## Purpose
This header implements a bounded lock-free double-ended queue used by the parallel subsystem, especially where one side may be stolen concurrently.

## Important APIs/Data Structures
- Class template `_RestrictedBoundedConcurrentQueue<_Tp>`.
- Internal storage:
  - `_M_base`: cyclic buffer.
  - `_M_max_size`: capacity.
  - `_M_borders`: encoded front/back indices packed into one `_CASable`.
- Public methods:
  - constructor/destructor
  - `push_front`
  - `pop_front`
  - `pop_back`

## Control Flow
1. Construction allocates the buffer and initializes encoded borders to `(0,0)`.
2. `push_front` decodes the current borders, writes at the front slot, and atomically increments the front index.
3. `pop_front` repeatedly snapshots borders and tries a compare-and-swap that decrements the front index.
4. `pop_back` similarly snapshots borders and tries a compare-and-swap that increments the back index.
5. Both pop operations loop until success or until the queue is observed empty.

## Dependencies
- `parallel/types.h` for `_SequenceIndex` and `_CASable`.
- `parallel/base.h` and `parallel/compatibility.h` for encode/decode helpers and atomic primitives such as `__compare_and_swap` and `__fetch_and_add`.
- OpenMP flush directives are used as memory-ordering aids.

## Integration Points
- The queue matches work-stealing-style usage: one owner can push/pop at the front while stealers pop from the back.
- It is a reusable primitive for task scheduling inside the parallel library rather than a general STL container.

## Risks
- The concurrency contract is narrow: `push_front` and `pop_front` must not run concurrently with each other.
- No bounds checks beyond assertion mode; overflowing capacity would corrupt the ring buffer.
- Correctness depends on custom packed-index encoding and platform atomic guarantees.

## Test/Build Signals
- Header-only concurrent primitive with OpenMP flushes but no direct parallel region.
- Assertions check that logical size does not exceed capacity.
- Good tests would exercise empty queue behavior, wraparound at capacity, and concurrent owner/stealer patterns.
