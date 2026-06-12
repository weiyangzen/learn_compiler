# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/partial.sort.copy/ranges_partial_sort_copy.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::partial_sort_copy` for iterator/sentinel and range overloads. It covers constraints, result aliasing, iterator return positions, custom comparators, projections, and move-only output support from P2404.

## Important APIs/data structures
Important APIs are both `std::ranges::partial_sort_copy` overload families and the alias `std::ranges::partial_sort_copy_result`, asserted to equal `std::ranges::in_out_result`. The file defines `HasPartialSortCopyIter`, `HasPartialSortCopyRange`, `test_one`, and iterator-combination helpers over input and output sentinel variants.

## Control flow
Constraint `static_assert`s reject invalid input iterators/ranges, invalid sentinels, non-random-access outputs, non-copyable destinations, unsortable outputs, and non-comparable element pairs, while accepting `MoveOnly` output. Runtime/constexpr checks sort reference copies with `std::sort`, then test every output capacity including capacity greater than input size for multiple data patterns. Later blocks verify `std::ranges::greater` and two projections that reverse the perceived order.

## Dependencies
Depends on `<algorithm>`, `<array>`, `<cassert>`, `<concepts>`, `<functional>`, `<ranges>`, `<utility>`, `MoveOnly.h`, `almost_satisfies_types.h`, and `test_iterators.h`. It is C++20-only.

## Integration points
The test integrates the ranges result-object framework with sorting algorithms by validating `.in` and `.out` in returned `in_out_result` objects. It also exercises borrowed iterator behavior indirectly through range overload result types.

## Risks
Risks include overconstrained output requirements, wrong return member values, mishandled sentinels, projection not applied consistently to input and output, or failure with move-only output elements. The test intentionally avoids a full matrix of every input iterator category to keep compile time bounded.

## Test/build signals
Build success includes all constraint `static_assert`s, runtime assertions, and `static_assert(test())`.
