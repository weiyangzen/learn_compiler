# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.is_permutation/ranges.is_permutation.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::is_permutation` iterator/sentinel and range overloads, including concepts, projections, custom predicates, mixed iterator categories, and complexity-count expectations.

## Important APIs/Data Structures
It exercises `std::ranges::is_permutation` with iterator/sentinel pairs and ranges. Important fixtures are `HasIsPermutationIt`, `HasIsPermutationR`, `Data<N,M>`, `counting_predicate`, `counting_projection`, `std::ranges::subrange`, and libc++ test iterator wrappers.

## Control Flow
Compile-time concept checks reject invalid forward iterators, sentinels, ranges, and indirectly incomparable types. Runtime/constexpr templates run identical, reversed, swapped, unequal-length, empty, and singleton cases across many iterator combinations, then verify custom comparator/projection behavior and selected predicate/projection call counts.

## Dependencies
The file depends on `<algorithm>`, `<array>`, `<concepts>`, `<list>`, `<ranges>`, `<cassert>`, and libc++ helpers `almost_satisfies_types.h`, `counting_predicates.h`, `counting_projection.h`, and `test_iterators.h`.

## Integration Points
It sits in the C++20 ranges algorithm suite and validates the public niebloid interface against libc++'s iterator test matrix. Borrowed subranges and sentinel wrappers exercise the same paths used by user ranges.

## Risks
Complexity assertions are limited to selected cases and do not prove the full big-O requirement. The test uses small arrays, so regressions that only appear with large duplicate partitions may escape. Concept aliases must stay aligned with the standard wording as ranges constraints evolve.

## Test/Build Signals
Passing signals include rejected invalid overloads at compile time, correct boolean results for both overload families, projection/predicate invocation through `std::invoke`, zero predicate calls for random-access length mismatch, and C++20 constexpr success.
