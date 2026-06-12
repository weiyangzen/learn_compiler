# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.starts_with/ranges.starts_with.pass.cpp

## Purpose
This C++23 test validates `std::ranges::starts_with` for iterator/sentinel and range overloads, including input iterators, predicates, projections, and invoke semantics.

## Important APIs/Data Structures
It exercises `std::ranges::starts_with(first1,last1,first2,last2,pred,proj1,proj2)` and range overloads. Helpers include `HasStartsWithIt`, `HasStartsWithR`, `types::cpp20_input_iterator_list`, `sized_sentinel`, `std::ranges::subrange`, and member-function projection/predicate fixtures.

## Control Flow
Static assertions verify that input iterators are accepted while invalid sentinels and indirectly incomparable types are rejected. The templated checks cover matching prefixes, mismatches, identical ranges, prefix longer than range, empty prefix, empty range, custom predicate, custom projections, sized sentinels, and member-pointer invoke behavior.

## Dependencies
Dependencies are `<algorithm>`, `<array>`, `<ranges>`, `<cassert>`, `almost_satisfies_types.h`, `test_iterators.h`, and `type_algorithms.h`. Lit gates exclude standards before C++23.

## Integration Points
It covers the ranges non-modifying C++23 API and uses libc++'s iterator type matrix to ensure both plain and sized sentinel paths work.

## Risks
Only small arrays are tested, and one predicate case intentionally returns false rather than showing a true custom-predicate match. Constraint assertions must track standard concept wording.

## Test/Build Signals
Passing signals include correct boolean results for all prefix boundary cases, acceptance of input iterator categories, rejection of bad sentinels/comparability, projection and member-pointer invocation, and constexpr success.
