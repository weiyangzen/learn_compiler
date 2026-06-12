# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.intersection/set_intersection_comp.pass.cpp

## Purpose
This test validates `std::set_intersection` with a custom comparator supplied by sortable helper types.

## Important APIs/Data Structures
- `std::set_intersection(first1, last1, first2, last2, result, comp)`.
- `TrivialSortableWithComp` and `NonTrivialSortableWithComp`.
- `typename T::Comparator` for ordering and `T::less` for result comparison.
- Full matrix of source and output iterator wrappers.

## Control Flow
Nested templates enumerate iterator combinations. `test4` computes intersection results in both source orders using `typename T::Comparator()`, checks expected outputs, and verifies untouched buffer tail slots. `test` runs both helper element types, and `main` adds C++20 constexpr validation.

## Dependencies
Uses `<algorithm>`, `<cassert>`, libc++ test macros/iterators, and `sortable_helpers.h`.

## Integration Points
The file covers the comparator overload of classic set intersection.

## Risks
Expected results rely on the custom comparator's sorted order. The swapped-input case deliberately checks that copied representatives come from the first range.

## Test/Build Signals
Runtime and compile-time assertions validate comparator overload behavior, output iterator return, and constexpr readiness.
