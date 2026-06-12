# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/max_element_comp.pass.cpp

## Purpose
Tests comparator overload `std::max_element(first, last, comp)` with `std::greater<int>`.

## Important APIs/Data Structures
Uses `std::max_element`, `std::greater<int>`, shuffled dynamic arrays, iterator adapters, and `test_eq0` for all-equal ranges.

## Control Flow
The main helper shuffles sequential arrays and verifies the returned iterator is maximal according to `greater`. Empty ranges return `last`. `test_eq()` confirms all-equal ranges return the first iterator for both `less` and `greater`.

## Dependencies
Includes `<functional>`, `<random>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
Checks comparator semantics, tie-breaking, and constexpr comparator support.

## Risks
The comparator reverses numeric intuition, so assertions must be read as comparator-relative maximum checks.

## Test/Build Signals
Runtime across iterator categories; C++14+ constexpr test uses a local `less` functor.
