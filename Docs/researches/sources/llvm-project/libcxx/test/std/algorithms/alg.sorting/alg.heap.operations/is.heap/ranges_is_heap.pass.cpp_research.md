# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/is.heap/ranges_is_heap.pass.cpp

## Purpose
Tests C++20 `std::ranges::is_heap` iterator/sentinel and range overloads, including constraints, custom comparators, and projections.

## Important APIs/Data Structures
Uses `std::ranges::is_heap`, `std::ranges::subrange`, `std::array`, `std::ranges::less`, `std::ranges::greater`, concepts such as `HasIsHeapIter`, and negative test types from `almost_satisfies_types.h`.

## Control Flow
Static assertions first validate overload availability and rejection of invalid iterators, sentinels, and comparators. Runtime/constexpr helpers run heap and non-heap inputs through random-access, contiguous, raw, const, and sentinel-wrapped iterator forms.

## Dependencies
Includes ranges, concepts, functional comparators, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
Targets the ranges algorithm front end and its projection/comparator forwarding to libc++ heap-checking internals.

## Risks
Expected results depend on exact heap layout examples. Constraint tests protect API shape but do not prove all substitution-failure diagnostics.

## Test/Build Signals
Marked unsupported before C++20. `main()` runs `test()` and `static_assert(test())`.
