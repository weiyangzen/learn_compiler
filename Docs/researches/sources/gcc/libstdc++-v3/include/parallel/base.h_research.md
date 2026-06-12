# Research: sources/gcc/libstdc++-v3/include/parallel/base.h

## Purpose
This is the foundational utility header for GNU parallel mode. It defines namespace wiring, thread-count helpers, comparator/binder adapters, pseudo-sequence abstractions, median-of-three selection, and the subsystem-wide assertion macro.

## Important APIs/data structures
- Namespace bridges: `std::__parallel`, `__gnu_parallel`, `__gnu_sequential`
- Runtime helpers: `__get_max_threads`, `__is_parallel`, `__rd_log2`
- Encoding helpers: `__encode2`, `__decode2`
- Generic operations: `min`, `max`
- Predicate/adaptor types: `_EqualFromLess`, `__unary_negate`, `__binder1st`, `__binder2nd`, `_EqualTo`, `_Less`, `_Plus`, `_Multiplies`
- Virtual constant-sequence support: `_PseudoSequenceIterator`, `_PseudoSequence`
- Pivot helper: `__median_of_three_iterators`
- Assertion macro: `_GLIBCXX_PARALLEL_ASSERT`

## Control flow
- `__get_max_threads` clamps OpenMP’s maximum thread count to at least 1.
- `__rd_log2` repeatedly shifts right to compute floor log2.
- `__median_of_three_iterators` uses nested comparator branches to return the median iterator.
- `_PseudoSequence` exposes begin/end iterators over repeated virtual values rather than storing real elements.

## Dependencies
- `<bits/c++config.h>`
- `<bits/stl_function.h>`
- `<omp.h>`
- `parallel/features.h`
- `parallel/basic_iterator.h`
- `parallel/parallel.h`

## Integration points
- Nearly every other header in this subset depends on these helpers.
- `balanced_quicksort.h` uses `__binder2nd`, `__unary_negate`, `__rd_log2`, `__median_of_three_iterators`, and `_GLIBCXX_PARALLEL_ASSERT`.
- `losertree.h` uses `__rd_log2`.
- `for_each`, `find`, and merge-related headers rely on namespace exports and `__get_max_threads`.

## Risks
- Several adapters inherit deprecated `std::unary_function`/`std::binary_function`, so long-term maintenance depends on libstdc++ compatibility shims.
- `_PseudoSequenceIterator::operator++(int)` appears to construct from only `_M_pos++`, which is unusual and may be fragile if instantiated.
- The assertion macro becomes a no-op outside assertion-enabled builds, so some invariants are only debug-checked.

## Test/build signals
- Strong compile-time signal because many downstream headers instantiate these templates.
- Runtime debug signal comes from `_GLIBCXX_PARALLEL_ASSERT` usage in major algorithms.
