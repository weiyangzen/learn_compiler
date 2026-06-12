# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.adjacent.find/ranges.adjacent_find.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::adjacent_find` for iterator/sentinel and range overloads, including constraints, return type, edge cases, complexity counts, projections, and `std::invoke` use.

## Important APIs/Data Structures
The APIs are `std::ranges::adjacent_find(first,last,pred,proj)` and `std::ranges::adjacent_find(range,pred,proj)`. Concepts `HasAdjacentFindIt` and `HasAdjacentFindR` reject bad forward iterators, sentinels, and non-comparable values. `Data<N>` packages inputs and expected offsets.

## Control Flow
`test_iterators` runs match/no-match, first-match, two-element, single-element, and empty cases across iterator wrappers. `test()` adds dangling return checks for temporaries, exact predicate/projection counts for match and no-match paths, and member-function/member-projection invocation checks.

## Dependencies
It uses `<algorithm>`, `<array>`, `<cstddef>`, `<ranges>`, and helper headers `almost_satisfies_types.h` and `test_iterators.h`.

## Integration Points
This file enforces ranges overload constraints and borrowed/dangling behavior for adjacent-find.

## Risks
The test uses integer arrays and one custom struct for `invoke`; exotic proxy references are not emphasized.

## Test/Build Signals
Standards before C++20 are unsupported. Both runtime `test()` and `static_assert(test())` are required to pass.
