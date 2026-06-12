# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/minmax_element_comp.pass.cpp

## Purpose
Tests comparator overload `std::minmax_element(first, last, comp)` with `std::greater<int>`.

## Important APIs/Data Structures
Uses `std::minmax_element`, `std::greater<int>`, `std::pair<Iter, Iter>`, shuffled dynamic arrays, all-equal arrays, and iterator adapters.

## Control Flow
The helper verifies all values fall between the comparator-relative min and max iterators. Empty ranges return `{last,last}`. An all-equal case confirms first minimum and last maximum tie behavior under the comparator.

## Dependencies
Includes `<functional>`, `<random>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
Checks comparator-aware pair selection, tie behavior, and constexpr support for min/max element algorithms.

## Risks
Comparator-relative ordering is reversed numerically, so exact value expectations are limited to constexpr coverage.

## Test/Build Signals
Runtime across iterator categories; C++14+ constexpr check with custom `less` functor.
