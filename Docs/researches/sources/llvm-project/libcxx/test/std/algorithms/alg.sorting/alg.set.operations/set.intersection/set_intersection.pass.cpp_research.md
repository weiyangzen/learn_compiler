# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.intersection/set_intersection.pass.cpp

## Purpose
This legacy algorithm test validates `std::set_intersection` with default ordering over multiple input and output iterator categories and sortable helper types.

## Important APIs/Data Structures
- `std::set_intersection(first1, last1, first2, last2, result)`.
- `TrivialSortable` and `NonTrivialSortable`.
- libc++ iterator wrappers for source and output ranges.
- Expected result arrays verified with `std::lexicographical_compare` and `T::less`.

## Control Flow
Nested template functions enumerate all combinations of first input iterator, second input iterator, and output iterator category. `test4` computes intersections for helper arrays in both source orders, verifies output contents, and asserts remaining output buffer slots are untouched. `test` runs trivial and non-trivial sortable cases; `main` runs runtime and C++20 constexpr paths.

## Dependencies
Includes `<algorithm>`, `<cassert>`, and libc++ `test_macros.h`, `test_iterators.h`, and `sortable_helpers.h`.

## Integration Points
This file covers the classic set-intersection algorithm in libc++.

## Risks
The fixture arrays are sorted by helper-specific ordering. The expected outputs differ when the first and second input ranges are swapped, reflecting stable selection from the first range.

## Test/Build Signals
Assertions validate output values and no extra writes. C++20 `static_assert(test())` checks constexpr support.
