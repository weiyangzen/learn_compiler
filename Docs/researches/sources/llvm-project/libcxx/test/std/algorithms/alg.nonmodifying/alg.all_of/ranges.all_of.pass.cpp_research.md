# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.all_of/ranges.all_of.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::all_of` for iterator/sentinel and range overloads, including constraints, projections, complexity counts, and `std::invoke`.

## Important APIs/Data Structures
The APIs are `std::ranges::all_of(first,last,pred,proj)` and `std::ranges::all_of(range,pred,proj)`. Concepts `HasAllOfIt`, `HasAllOfItFunc`, `HasAllOfR`, and `HasAllOfRFunc` test iterator/range and predicate constraints.

## Control Flow
`test_iterators` runs simple true cases, empty-range truth, exact predicate/projection counts for all-true ranges, and false cases. `test()` expands input iterator categories and validates member-pointer projection invocation.

## Dependencies
It includes `<algorithm>`, `<array>`, `<ranges>`, and helper headers `almost_satisfies_types.h` and `test_iterators.h`.

## Integration Points
This file covers the ranges version of all-of and complements classic and PSTL tests.

## Risks
It does not explicitly assert short-circuit counts for early-failure cases, only full traversal counts for all-true cases.

## Test/Build Signals
C++03 through C++17 are unsupported. Runtime and `static_assert(test())` both run.
