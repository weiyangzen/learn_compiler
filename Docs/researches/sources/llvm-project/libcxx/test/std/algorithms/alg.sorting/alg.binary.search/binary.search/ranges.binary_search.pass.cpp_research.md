# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.binary.search/binary.search/ranges.binary_search.pass.cpp

## Purpose
This C++20 test validates `std::ranges::binary_search` iterator/sentinel and range overloads, including concepts, custom comparators, projections, borrowed behavior, and constexpr execution.

## Important APIs/Data Structures
It exercises `std::ranges::binary_search(first,last,value,comp,proj)` and `std::ranges::binary_search(range,value,comp,proj)`. Concept probes are named `HasLowerBoundIt`, `HasLowerBoundR`, and `HasLowerBoundPred` despite targeting binary search.

## Control Flow
Static assertions reject input-only iterators, invalid forward iterators, non-comparable element types, and invalid predicates. Runtime checks cover found values, custom descending comparator, projection shifting, duplicate matches, values below/above range, singleton ranges, even/odd lengths, near-miss gaps, member-pointer projections, empty ranges, and non-const comparator call operators.

## Dependencies
Dependencies are `<algorithm>`, `<array>`, `<functional>`, `<ranges>`, `<cassert>`, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
The file validates the ranges binary-search niebloid and its use of `indirect_strict_weak_order`, projections, and borrowed range return rules in libc++.

## Risks
Concept helper names are copied from lower-bound tests, which can confuse maintenance. Like other binary-search tests, behavior on unsorted ranges is intentionally not covered.

## Test/Build Signals
Passing signals include compile-time constraint enforcement, exact `bool` return type, correct range/iterator overload results, projection and member-pointer invocation, non-const comparator support, empty-range false, and constexpr success.
