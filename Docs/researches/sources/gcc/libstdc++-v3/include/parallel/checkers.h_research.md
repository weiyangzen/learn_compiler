# Research: sources/gcc/libstdc++-v3/include/parallel/checkers.h

## Purpose
This header provides a small correctness helper, `__is_sorted`, used by parallel algorithms to validate that merge and sort outputs remain ordered when `_GLIBCXX_PARALLEL_ASSERTIONS` is enabled elsewhere.

## Important APIs/data structures
- `__gnu_parallel::__is_sorted(_IIter __begin, _IIter __end, _Compare __comp)`: linear sortedness checker over an iterator range.

## Control flow
- Returns early for empty ranges.
- Walks the range once while tracking the previous iterator.
- Fails immediately if `__comp(*current, *recent)` indicates an inversion.
- Returns `true` after a full pass if no inversion is found.

## Dependencies
- `<cstdio>` is included but not used in the visible implementation.
- `<bits/stl_algobase.h>`
- `<bits/stl_function.h>`

## Integration points
- Referenced by assertion-enabled code in heavier algorithm headers such as `balanced_quicksort.h` and `multiway_merge.h`.
- Serves as a debugging backstop rather than a production algorithm component.

## Risks
- The check is O(n), so assertion builds of large parallel merges/sorts pay nontrivial validation cost.
- Comparator correctness is assumed; a non-strict or inconsistent comparator can produce misleading assertion results.

## Test/build signals
- Useful signal in debug/assertion builds because callers use it to assert sorted outputs.
- No standalone tests or build knobs are defined here beyond normal compilation.
