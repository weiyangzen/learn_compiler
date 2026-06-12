# Research: sources/gcc/libstdc++-v3/include/parallel/basic_iterator.h

## Purpose
This header is a thin aggregation point for libstdc++ iterator primitives used by the parallel extension. It centralizes inclusion of iterator traits, iterator categories, and standard iterator adaptors without introducing any parallel-specific logic.

## Important APIs/data structures
- `std::iterator_traits` support comes indirectly from `<bits/stl_iterator_base_types.h>`.
- Iterator utility functions such as `std::distance` and `std::advance` come indirectly from `<bits/stl_iterator_base_funcs.h>`.
- Standard iterator adaptor definitions come from `<bits/stl_iterator.h>`.

## Control flow
There is no executable control flow. The file only establishes a stable include boundary guarded by `_GLIBCXX_PARALLEL_BASIC_ITERATOR_H`.

## Dependencies
- `<bits/c++config.h>`
- `<bits/stl_iterator_base_types.h>`
- `<bits/stl_iterator_base_funcs.h>`
- `<bits/stl_iterator.h>`

## Integration points
Many other `parallel/*.h` headers include this file instead of pulling iterator internals individually, for example `omp_loop.h`, `merge.h`, `iterator.h`, and `multiway_mergesort.h`.

## Risks
- Because it re-exports internal libstdc++ iterator headers, changes in those internal headers can ripple through parallel-mode compilation.
- There is no local abstraction here; any iterator API mismatch must be handled by downstream headers.

## Test/build signals
- Build signal is purely compile-time: successful inclusion confirms internal iterator headers are available.
- No runtime behavior or local assertions exist in this header.
