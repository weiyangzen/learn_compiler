# Research: sources/gcc/libstdc++-v3/include/bits/stl_raw_storage_iter.h

## Purpose

This header provides the deprecated `std::raw_storage_iterator`, an output iterator adaptor for writing objects into uninitialized storage by constructing them in place. It exists for old generic algorithms and memory-oriented code, not as a modern primary abstraction.

## Important APIs and data structures

- `template<class _OutputIterator, class _Tp> class raw_storage_iterator`
  - inherits from the deprecated `std::iterator` base,
  - stores the wrapped iterator in protected member `_M_iter`,
  - `operator*` returns the iterator adaptor itself,
  - `operator=(const _Tp&)` constructs an object at `addressof(*_M_iter)`,
  - C++11 adds `operator=(_Tp&&)` for move construction,
  - pre/post increment advance the wrapped iterator,
  - `base()` exposes the underlying iterator.

## Control flow

- Assignment is the core operation:
  - dereference the wrapped output position,
  - take its address with `std::__addressof`,
  - call `std::_Construct` with either an lvalue or moved value.
- Increment operators simply advance `_M_iter`.
- There is no destruction path or ownership logic; this adaptor only performs placement-style construction.

## Dependencies

- It relies on `std::_Construct` and `std::__addressof`, which are declared in other internal headers included before this header in normal library use.
- The file locally suppresses deprecation warnings around `std::iterator`.
- It is controlled by C++11 support for the move-assignment overload.

## Integration points

- Intended for generic algorithms that produce output into raw memory buffers.
- Conceptually pairs with uninitialized-memory utilities rather than regular container insertion.
- `base()` makes it possible for callers or algorithms to recover the underlying iterator after constructing elements.

## Risks

- The class is deprecated, so it is compatibility baggage and not a preferred implementation target.
- It assumes the destination points into valid uninitialized storage; misuse can easily produce double construction, aliasing issues, or lifetime bugs.
- It performs construction but never cleanup, so callers must manage destruction manually.
- Because it models output iteration over raw storage, exception safety depends entirely on the surrounding algorithm.

## Test/build signals

- The class is marked `_GLIBCXX17_DEPRECATED`, so deprecation diagnostics are an expected build-time signal in modern modes.
- Two documented defect fixes are embedded in the file:
  - move construction support,
  - the `base()` accessor.
- The small surface suggests tests should focus on object lifetime behavior, moved-value construction, increment sequencing, and deprecation warnings.
