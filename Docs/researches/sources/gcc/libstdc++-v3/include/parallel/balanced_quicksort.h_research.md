# Research: sources/gcc/libstdc++-v3/include/parallel/balanced_quicksort.h

## Purpose
This header implements the dynamically load-balanced parallel quicksort variant (`qsb`) for GNU parallel mode. It mixes recursive parallel partitioning with local sequential quicksort plus work stealing to keep threads busy on uneven partitions.

## Important APIs/data structures
- `_QSBThreadLocal<_RAIter>`:
  - `_M_initial`
  - `_M_leftover_parts`
  - `_M_num_threads`
  - `_M_elements_leftover`
  - `_M_global`
- Core routines:
  - `__qsb_divide`
  - `__qsb_conquer`
  - `__qsb_local_sort_with_helping`
  - `__parallel_sort_qsb`
- Key helpers from dependencies:
  - `__median_of_three_iterators`
  - `__parallel_partition`
  - `_RestrictedBoundedConcurrentQueue`
  - `_RandomNumber`

## Control flow
- `__parallel_sort_qsb` initializes per-thread storage, a global remaining-elements counter, and queue capacity proportional to `num_threads * (log2(n) + 1)`.
- `__qsb_conquer` recursively partitions a range while splitting allowed thread budget proportionally to the left partition size.
- Once a subproblem is small or limited to one thread, control shifts to `__qsb_local_sort_with_helping`.
- Local sorting uses randomized pivots, sequential partitioning, and special handling for large equal-key regions.
- Larger leftover subranges are pushed onto a local deque-like concurrent queue.
- When a thread exhausts local work, it decrements the shared leftover counter and repeatedly attempts to steal large pieces from other threads until work is gone.

## Dependencies
- `parallel/basic_iterator.h`
- `<bits/stl_algo.h>`
- `<bits/stl_function.h>`
- `parallel/settings.h`
- `parallel/partition.h`
- `parallel/random_number.h`
- `parallel/queue.h`
- Debug-only: `parallel/checkers.h`, `unistd.h`

## Integration points
- Intended as one sort backend selectable through parallel settings and feature macros.
- Depends on base-layer binders, assertions, and yield support from other parallel headers.
- Uses OpenMP nested/section-based parallel regions inside recursive conquer steps.

## Risks
- Complex interaction between recursion, OpenMP nested regions, shared leftover counters, and work-stealing queues makes this one of the highest-risk headers in the subset.
- Manual termination logic depends on `_M_elements_leftover` being updated consistently.
- Debug code includes timeout-style deadlock detection heuristics, which suggests historical sensitivity to hangs.
- Load balancing quality depends on partition quality and `_Settings::sort_qsb_base_case_maximal_n`.

## Test/build signals
- Assertion builds perform strong partition and queue-emptiness checks.
- Requires OpenMP and the supporting partition/queue/random infrastructure.
- Runtime tests should include skewed distributions, all-equal inputs, and small/large thresholds because the implementation has explicit paths for those cases.
