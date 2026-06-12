# Research: sources/gcc/libstdc++-v3/include/parallel/set_operations.h

## Purpose
This header implements parallel random-access versions of the standard set algorithms: union, intersection, difference, and symmetric difference.

## Important APIs/Data Structures
- Operation functors:
  - `__union_func`
  - `__intersection_func`
  - `__difference_func`
  - `__symmetric_difference_func`
- Shared helper `__parallel_set_operation(...)`.
- Small helper `__copy_tail(...)`.
- Each operation functor defines:
  - `_M_invoke(...)` to emit one block’s output
  - `__count(...)` to precompute output length
  - empty-range handlers

## Control Flow
1. `__parallel_set_operation` handles trivial empty-range cases.
2. It computes a combined rank space over both sorted inputs.
3. Threads split that rank space and use `multiseq_partition` to find block boundaries in each input sequence.
4. Boundary adjustment avoids splitting between globally equal elements.
5. Thread 0 copies the first block immediately; other threads count output sizes for their blocks.
6. After a barrier, prefix-style offset accumulation determines each block’s output start.
7. Threads copy their assigned block outputs, and thread 0 finishes the tail block and returns the final iterator.

## Dependencies
- `<omp.h>`.
- `parallel/settings.h`.
- `parallel/multiseq_selection.h` for rank-based partitioning across multiple sorted sequences.
- Standard iterator and copy operations.

## Integration Points
- The four exported helpers `__parallel_set_union`, `__parallel_set_intersection`, `__parallel_set_difference`, and `__parallel_set_symmetric_difference` are thin wrappers around the generic engine.
- Comparator behavior is injected via each functor’s `_M_comp`.

## Risks
- Correctness depends on sorted input; the file does not validate that precondition.
- Equal-element boundary adjustment is subtle and easy to break if `multiseq_partition` semantics change.
- Output iterators are advanced arithmetically in places, so practical use expects random-access or similarly capable output destinations.

## Test/Build Signals
- Uses OpenMP parallel regions and barriers.
- Good tests should cover duplicate values across both ranges, empty inputs, highly imbalanced sizes, and exact output length accounting.
- The two-phase count-then-copy structure is a strong signal that the algorithm prioritizes deterministic output placement over streaming simplicity.
