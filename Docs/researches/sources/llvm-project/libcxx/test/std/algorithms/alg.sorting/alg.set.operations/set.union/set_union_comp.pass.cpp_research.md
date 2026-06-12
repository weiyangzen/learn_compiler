# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.union/set_union_comp.pass.cpp

## Purpose
This test validates the comparator overload of `std::set_union` using sortable helper element types with explicit comparator objects.

## Important APIs/Data Structures
- `std::set_union(first1, last1, first2, last2, result, comp)`.
- `TrivialSortableWithComp` and `NonTrivialSortableWithComp`.
- `typename T::Comparator` for ordering and `T::less` for expected-output comparison.
- Full iterator matrix for both input ranges and output range.

## Control Flow
Nested template functions run the comparator overload for all input/output iterator combinations. `test4` computes set union in both source orders, checks the expected merged outputs, and verifies no writes occur past the returned iterator. `test` covers both sortable helper types; `main` includes C++20 constexpr checking.

## Dependencies
Includes `<algorithm>`, `<cassert>`, and libc++ test macro, iterator, and sortable helper headers.

## Integration Points
This file covers custom-comparator behavior for classic set union in libc++.

## Risks
Input arrays must stay sorted under the helper comparator. Swapped inputs intentionally produce different representative objects, so expected arrays must remain order-sensitive.

## Test/Build Signals
Runtime assertions and `static_assert(test())` validate comparator behavior and constexpr support.
