# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.nth.element/nth_element_comp.pass.cpp

## Purpose
This test validates `std::nth_element` with a custom comparator, specifically `std::greater<T>`. It ensures descending-order partition semantics, permutation preservation, random-access iterator coverage, move-only element support, and constexpr behavior.

## Important APIs/Data Structures
- `std::nth_element(first, nth, last, comp)`.
- `std::greater<T>` as the comparator.
- `std::is_permutation` and `MoveOnly`.
- `random_access_iterator<T*>` and raw pointer iterator cases.

## Control Flow
`test<T, Iter>` iterates over prefixes and nth positions, runs `nth_element` with `std::greater<T>`, asserts permutation preservation, verifies no element to the left is less than the nth value, and no element to the right is greater, then restores the original data. Targeted arrays check expected nth values for middle, high, and low positions under descending order. `main` runs `int`, C++11 move-only cases, and C++20 constexpr assertions.

## Dependencies
Uses standard algorithm/assert/functional headers plus libc++ test macros, iterator wrappers, and `MoveOnly.h`.

## Integration Points
The file covers the comparator overload of the classic libc++ `nth_element` algorithm.

## Risks
Like the default overload, full output ordering is unspecified. Assertions must remain comparator-relative; changing them to natural-order assumptions would be incorrect.

## Test/Build Signals
Passing assertions confirm comparator-directed partitioning and result preservation. C++20 compile-time assertions validate constexpr operation.
