# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.symmetric.difference/set_symmetric_difference.pass.cpp

## Purpose
This legacy algorithm test validates `std::set_symmetric_difference` with default ordering across input and output iterator category combinations.

## Important APIs/Data Structures
- `std::set_symmetric_difference(first1, last1, first2, last2, result)`.
- `TrivialSortable` and `NonTrivialSortable`.
- Output buffer tail checks using value-initialized helper objects.
- Iterator wrappers for C++17 input through raw pointers and multiple output categories.

## Control Flow
Nested templates enumerate input1, input2, and output iterator categories. `test4` computes symmetric difference in both source orders, verifies the merged output equals the expected five-element sequence, and asserts all positions past the returned output iterator remain untouched. `test` runs the two helper element types; `main` includes C++20 constexpr validation.

## Dependencies
Uses `<algorithm>`, `<cassert>`, and libc++ test helper headers `test_macros.h`, `test_iterators.h`, and `sortable_helpers.h`.

## Integration Points
This file covers the classic default-comparator symmetric-difference algorithm.

## Risks
Expected values depend on helper-specific ordering. Symmetric difference output is the same for both input orders in this fixture, but that is not a general stability guarantee.

## Test/Build Signals
Runtime assertions validate output and no extra writes. C++20 `static_assert(test())` validates constexpr support.
