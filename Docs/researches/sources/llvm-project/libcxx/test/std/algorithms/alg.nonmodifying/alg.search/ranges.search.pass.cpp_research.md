# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.search/ranges.search.pass.cpp

## Purpose
This C++20 test validates `std::ranges::search` for finding a subsequence, including iterator/sentinel and range overloads, constraints, predicates, projections, and first-match semantics.

## Important APIs/Data Structures
It exercises `std::ranges::search(first1,last1,first2,last2,pred,proj1,proj2)` and `std::ranges::search(range1,range2,pred,proj1,proj2)`. Fixtures include `HasSearchIt`, `HasSearchR`, `std::ranges::subrange`, sentinel wrappers, and libc++ forward/bidirectional/random-access/contiguous iterators.

## Control Flow
Compile-time checks reject invalid forward iterators, sentinels, ranges, and indirectly incomparable element types. Templated runtime checks cover matches at front/back, no match, identical range/pattern, pattern longer than range, empty pattern, empty searched range, repeated first matches, custom predicate, custom projections, and `std::invoke` behavior.

## Dependencies
Dependencies are `<algorithm>`, `<array>`, `<ranges>`, `<cassert>`, `almost_satisfies_types.h`, and `test_iterators.h`. The file is C++20-only.

## Integration Points
It validates the ranges search niebloid in the non-modifying algorithm suite and exercises borrowed subrange result typing across libc++ iterator wrappers.

## Risks
The scenarios are small and do not measure worst-case search complexity. Constraint checks depend on local almost-satisfies fixtures remaining aligned with the current concepts.

## Test/Build Signals
Passing signals include exact `std::ranges::subrange<Iter1,Iter1>` results, correct begin/end positions, first occurrence selection, predicate/projection use, and constexpr success.
