# Research: sources/gcc/libstdc++-v3/include/parallel/tags.h

## Purpose
This header defines the compile-time tag types used to request sequential execution, generic parallel execution, or specific parallel algorithm variants.

## Important APIs/Data Structures
- Base tags:
  - `sequential_tag`
  - `parallel_tag`
  - `default_parallel_tag`
- Load-balancing and strategy tags:
  - `balanced_tag`
  - `unbalanced_tag`
  - `omp_loop_tag`
  - `omp_loop_static_tag`
  - `exact_tag`
  - `sampling_tag`
- Sorting tags:
  - `multiway_mergesort_tag`
  - `multiway_mergesort_exact_tag`
  - `multiway_mergesort_sampling_tag`
  - `quicksort_tag`
  - `balanced_quicksort_tag`
- Find tags:
  - `growing_blocks_tag`
  - `constant_size_blocks_tag`
  - `equal_split_tag`

## Control Flow
The only real logic lives in `parallel_tag`:
1. The constructor optionally stores a requested thread count.
2. `__get_num_threads()` returns the stored count or falls back to `omp_get_max_threads()`.
3. Derived tags inherit that behavior and act as compile-time selectors in overload resolution.

## Dependencies
- `<omp.h>` for `omp_get_max_threads`.
- `parallel/types.h` for `_ThreadIndex`.

## Integration Points
- Used directly by sort dispatch in `sort.h` and by many algorithm overload sets across parallel mode.
- Complements the run-time enums in `types.h`; tags affect overload resolution while enums affect dynamic policy.

## Risks
- Tags encode API surface in type form, so misuse can silently pick a different overload rather than fail loudly.
- Several derived tags are marker-only and rely on consumers to interpret them consistently.

## Test/Build Signals
- Header-only type definitions with minimal executable code.
- A basic behavioral test should confirm thread-count propagation through `parallel_tag`.
- Compile-time overload selection tests are important because that is the primary function of this file.
