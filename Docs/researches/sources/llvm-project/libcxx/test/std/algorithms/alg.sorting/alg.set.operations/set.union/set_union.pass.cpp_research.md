# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.union/set_union.pass.cpp

## Purpose
This legacy algorithm test validates `std::set_union` with default ordering across combinations of input and output iterator categories.

## Important APIs/Data Structures
- `std::set_union(first1, last1, first2, last2, result)`.
- `TrivialSortable` and `NonTrivialSortable`.
- Iterator wrappers for both inputs and outputs.
- Expected outputs checked through `std::lexicographical_compare` with `T::less`.

## Control Flow
Nested templates enumerate first input, second input, and output iterator categories. `test4` computes union in both input orders, verifies expected merged output sequences, and asserts untouched output buffer slots remain default-valued. `test` covers trivial and non-trivial sortable helper types. `main` runs runtime and C++20 constexpr tests.

## Dependencies
Uses `<algorithm>`, `<cassert>`, and libc++ `test_macros.h`, `test_iterators.h`, and `sortable_helpers.h`.

## Integration Points
This file covers the classic set-union default overload in libc++.

## Risks
Expected output differs when input ranges are swapped because stable representative selection comes from the first range. The helper element ordering is not plain numeric ordering.

## Test/Build Signals
Assertions validate output and returned output iterator boundaries. C++20 `static_assert` validates constexpr support.
