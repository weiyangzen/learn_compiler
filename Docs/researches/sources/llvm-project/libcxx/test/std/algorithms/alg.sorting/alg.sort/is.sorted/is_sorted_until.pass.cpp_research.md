# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/is_sorted_until.pass.cpp

## Purpose
This legacy algorithm test validates `std::is_sorted_until` with default ordering. It checks the returned iterator for sorted prefixes across small binary sequences and iterator categories.

## Important APIs/Data Structures
- `std::is_sorted_until(first, last)`.
- Forward, bidirectional, random-access, and raw pointer iterator wrappers.
- C++20 `test_constexpr` for representative returned pointer offsets.
- Fixed binary arrays of lengths 1 through 4.

## Control Flow
`test<Iter>` verifies empty and singleton behavior, then enumerates binary patterns and asserts the returned iterator equals the first position after the sorted prefix, or `last` for fully sorted ranges. `main` runs all iterator categories and C++20 constexpr checks.

## Dependencies
Includes `<algorithm>`, `<iterator>`, `<cassert>`, and libc++ `test_macros.h`/`test_iterators.h`.

## Integration Points
This file validates classic sorted-prefix detection for forward and stronger iterators.

## Risks
Returned iterator positions are exact and sensitive to off-by-one errors. Coverage is intentionally exhaustive for small binary inputs but not large random inputs.

## Test/Build Signals
Runtime assertions verify exact iterator offsets. `static_assert(test_constexpr())` confirms C++20 constexpr behavior.
