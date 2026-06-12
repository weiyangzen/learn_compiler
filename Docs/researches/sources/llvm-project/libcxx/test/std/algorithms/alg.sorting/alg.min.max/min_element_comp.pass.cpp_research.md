# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/min_element_comp.pass.cpp

## Purpose
Tests comparator overload `std::min_element(first, last, comp)` with `std::greater<int>`.

## Important APIs/Data Structures
Uses `std::min_element`, `std::greater<int>`, shuffled dynamic arrays, iterator adapters, and all-equal tie helpers.

## Control Flow
The main helper finds the comparator-relative minimum and verifies no element compares before it. Empty ranges return `last`. `test_eq()` confirms all-equal ranges return the first iterator for both `less` and `greater`.

## Dependencies
Includes `<functional>`, `<random>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
Checks comparator-aware minimum selection, tie-breaking, and constexpr comparator support.

## Risks
The reversed comparator makes numeric expectations counterintuitive; the test uses relational assertions rather than exact values for shuffled data.

## Test/Build Signals
Runtime across iterator categories; C++14+ constexpr check with a custom `less` functor.
