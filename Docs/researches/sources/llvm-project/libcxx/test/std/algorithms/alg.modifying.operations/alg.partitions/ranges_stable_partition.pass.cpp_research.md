# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.partitions/ranges_stable_partition.pass.cpp

## Purpose
C++20/C++26-oriented ranges test for `std::ranges::stable_partition`, checking stable ordering, returned subrange, constraints, projections, and iterator/sentinel support.

## Important APIs/Data Structures
`std::ranges::stable_partition`, `std::ranges::subrange`, `std::ranges::all_of`, `TEST_CONSTEXPR_CXX26`, concept probes, `UnaryPred`, and iterator wrappers. Expected arrays encode stable order explicitly.

## Control Flow
Compile-time concept checks reject invalid permutations, sentinels, predicates, and range forms. `test_one` runs both iterator/sentinel and range overloads, compares the full array to an expected stable layout, checks the returned partition boundary, and verifies both partition sides. Additional projection cases use negative predicates with negating projections.

## Dependencies
Requires `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<ranges>`, `almost_satisfies_types.h`, `test_iterators.h`, and `test_macros.h`. The file is not supported before C++20, while constexpr execution is guarded for C++26 via macro.

## Integration Points
Complements classic `stable_partition.pass.cpp` with the ranges overload surface and libc++'s `subrange` result conventions.

## Risks
Main risks are unstable reordering, wrong boundary subrange, mishandled projections, or accepting non-permutable iterators. Since stable partition may allocate internally, constexpr behavior is version-sensitive.

## Test/Build Signals
Static concept checks catch overload regressions. Runtime assertions validate order and boundary; constexpr validation is mediated by `TEST_CONSTEXPR_CXX26`.
