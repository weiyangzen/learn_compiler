# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.binary.search/lower.bound/ranges.lower_bound.pass.cpp

## Purpose
This C++20 test validates `std::ranges::lower_bound` iterator and range overloads with constraints, projections, custom predicates, borrowed ranges, dangling results, and constexpr behavior.

## Important APIs/Data Structures
It exercises `std::ranges::lower_bound(first,last,value,comp,proj)` and `std::ranges::lower_bound(range,value,comp,proj)`. Concept probes include `HasLowerBoundIt`, `HasLowerBoundR`, and `HasLowerBoundPred`.

## Control Flow
Static assertions reject input-only iterators, invalid forward iterators/ranges, non-comparable element types, and invalid predicates. Runtime cases cover found values, descending comparator, projection shifts, duplicate lower edge, all-less returning end, no-less returning first, singleton ranges, even/odd lengths, non-present middle insertion, member-pointer projections, member-function comparator invocation, empty ranges, dangling for temporaries, and borrowed iterator return.

## Dependencies
Dependencies are `<algorithm>`, `<array>`, `<functional>`, `<ranges>`, `<cassert>`, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
It validates the ranges lower-bound niebloid and the projection/comparator machinery shared by ranges binary-search algorithms.

## Risks
The iterator overload tests use same-type iterator/sentinel for most cases, with broader sentinel coverage mostly implicit. Behavior on non-partitioned input is not tested because it is outside the contract.

## Test/Build Signals
Passing signals include exact returned iterator type and position, compile-time constraint failures where expected, `std::invoke` use for projections and predicates, dangling/borrowed behavior, and constexpr success.
