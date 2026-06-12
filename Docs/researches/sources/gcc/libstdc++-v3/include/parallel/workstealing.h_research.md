# Research: sources/gcc/libstdc++-v3/include/parallel/workstealing.h

## Purpose
This header implements a generic work-stealing execution template for embarrassingly parallel operations over random-access ranges, with optional reduction into a final output.

## Important APIs/Data Structures
- `_Job<_DifferenceTp>`: per-thread job descriptor with volatile `_M_first`, `_M_last`, and `_M_load`.
- `__for_each_template_random_access_workstealing(...)`: main algorithm template parameterized by:
  - iterator type
  - operation state `_Op`
  - element-processing functor `_Fu`
  - reduction functor `_Red`
  - result type
- Uses `_Settings::workstealing_chunk_size` and `_Settings::cache_line_size`.

## Control Flow
1. The function computes the effective length and chunk size.
2. It allocates padded job records to reduce false sharing.
3. Each thread initializes its own contiguous job range and begins processing local chunks.
4. Work is consumed in chunk-sized reservations via atomic fetch-and-add on `_M_first`.
5. When a thread runs out of local work, it decrements the shared busy count.
6. Idle threads randomly probe victim queues and attempt to steal about half of a victim’s remaining load.
7. When all threads are idle, each thread contributes its accumulated local reduction into the shared output under a lock.

## Dependencies
- `parallel/parallel.h`, `parallel/random_number.h`, and `parallel/compatibility.h`.
- OpenMP for parallel regions, atomics, locks, barriers, and flushes.
- Random victim selection uses `_RandomNumber`.

## Integration Points
- Designed as a reusable backend for parallel algorithms like `for_each`, `transform`, or counting-style operations, depending on the supplied functors.
- Updates `__f._M_finish_iterator`, so the processing functor participates in the wider algorithm contract.

## Risks
- Correctness depends on subtle invariants between `_M_first`, `_M_last`, and `_M_load`.
- Reduction combines results under a single output lock, which can become a bottleneck for cheap per-element work.
- The custom work-stealing protocol predates standard task frameworks and may be harder to maintain or reason about.

## Test/Build Signals
- Strong OpenMP dependency.
- Tuning is externally visible through `workstealing_chunk_size` and `cache_line_size`.
- Useful tests should measure both correctness and load balancing under skewed workloads, small ranges, and bounded-prefix processing via `__bound`.
