# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.unique/ranges_unique.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::unique` for iterator/sentinel and range overloads, covering concept constraints, duplicate-compaction behavior, comparator/projection customization, and complexity requirements.

## Important APIs/Data Structures
The APIs are `std::ranges::unique(first,last,comp,proj)` and `std::ranges::unique(range,comp,proj)`, returning `std::ranges::subrange`. Concepts `HasUniqueIter` and `HasUniqueRange` validate permutable forward iterator and equivalence-relation constraints. `counting_predicate` and `counting_projection` measure required calls.

## Control Flow
`testUniqueImpl` runs both overloads and verifies the compacted prefix up to `result.begin()` plus `result.end() == last`. `testImpl` covers no duplicates, one duplicate group, multiple groups, all same, empty, and single-element cases. `test()` expands iterator/sentinel combinations, then checks custom comparator, projection, and complexity.

## Dependencies
The file includes `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<ranges>`, and helper headers `almost_satisfies_types.h`, `counting_predicates.h`, `counting_projection.h`, and `test_iterators.h`.

## Integration Points
It exercises libc++ ranges algorithm constraints and result typing, complementing legacy `unique` tests.

## Risks
The test validates the meaningful compacted prefix and returned invalidated suffix boundary, but does not care about unspecified values in the tail after compaction.

## Test/Build Signals
The file is unsupported before C++20. `main` runs `test()` and `static_assert(test())`.
