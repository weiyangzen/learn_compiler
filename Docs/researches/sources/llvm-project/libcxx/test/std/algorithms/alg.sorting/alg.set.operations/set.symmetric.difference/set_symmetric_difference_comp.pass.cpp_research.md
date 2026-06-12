# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.symmetric.difference/set_symmetric_difference_comp.pass.cpp

## Purpose
This test validates the comparator overload of `std::set_symmetric_difference` using sortable helper types with explicit comparators.

## Important APIs/Data Structures
- `std::set_symmetric_difference(first1, last1, first2, last2, result, comp)`.
- `TrivialSortableWithComp` and `NonTrivialSortableWithComp`.
- `typename T::Comparator` and `T::less`.
- Iterator category matrix for both inputs and output.

## Control Flow
Template layers run the comparator overload across all supported input/output iterator combinations. `test4` computes symmetric differences in both source orders, checks the expected output sequence, and ensures untouched output buffer slots remain defaulted. `test` covers trivial and non-trivial sortable helper types; `main` adds C++20 constexpr coverage.

## Dependencies
Includes standard algorithm/assert headers and libc++ `test_macros.h`, `test_iterators.h`, and `sortable_helpers.h`.

## Integration Points
The file validates custom-comparator support for classic symmetric difference.

## Risks
The arrays must be sorted under `T::Comparator`. Tail checks protect against algorithms writing too many elements.

## Test/Build Signals
Runtime and compile-time assertions validate output contents, returned output iterator, and constexpr support.
