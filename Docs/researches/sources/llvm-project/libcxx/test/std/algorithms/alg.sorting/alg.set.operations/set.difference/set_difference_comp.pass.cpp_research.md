# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.difference/set_difference_comp.pass.cpp

## Purpose
This test validates the comparator overload of `std::set_difference` using sortable helper types that provide custom comparators.

## Important APIs/Data Structures
- `std::set_difference(first1, last1, first2, last2, result, comp)`.
- `TrivialSortableWithComp` and `NonTrivialSortableWithComp`.
- `typename T::Comparator` and `T::less` for expected-output verification.
- Input and output iterator wrapper matrices.

## Control Flow
Template layers enumerate input iterator categories for both source ranges and output iterator categories. `test4` computes set differences in both directions with `typename T::Comparator()`, validates lexicographic equality to expected arrays, and checks no writes occur past the returned output iterator. `test` runs both sortable helper types; `main` adds C++20 constexpr checking.

## Dependencies
Uses standard algorithm/assert headers and libc++ test helpers: `test_macros.h`, `test_iterators.h`, and `sortable_helpers.h`.

## Integration Points
This file covers the classic set-difference comparator overload in libc++.

## Risks
Correctness depends on helper arrays being sorted according to `T::Comparator`. Result verification still uses `T::less` to compare helper values in expected order.

## Test/Build Signals
Runtime assertions and C++20 `static_assert` validate output contents, output iterator return, and constexpr behavior.
