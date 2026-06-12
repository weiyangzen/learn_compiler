# Research: sources/llvm-project/libcxx/include/__numeric/iota.h

## Purpose
Implements `std::iota`, filling a range with successive incremented values.

## Important APIs/data structures
The single public API is `iota(first, last, value)`, templated on forward iterator and value type.

## Control flow
The function loops from `first` to `last`, assigns the current value to `*first`, then increments both the iterator and value.

## Dependencies
It depends only on configuration macros.

## Integration points
Included by `<numeric>` and complemented by C++23 `ranges::iota` in `ranges_iota.h`.

## Risks
The value type must be incrementable and assignable to the iterator's reference. Long ranges can overflow arithmetic values according to the value type's normal semantics.

## Test/build signals
Tests should cover empty ranges, custom incrementable values, forward iterators, proxy output references, constexpr C++20 evaluation, and signed/unsigned overflow expectations.
