# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/ranges.minmax_element.pass.cpp

## Purpose
This C++20 test validates `std::ranges::minmax_element` iterator/sentinel and range overloads. It covers constraints, result aliases, iterator category support, comparator/projection behavior, borrowed/dangling results, duplicate tie semantics, empty ranges, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::minmax_element` returning `ranges::minmax_element_result<I>`.
- Alias check against `std::ranges::min_max_result`.
- Concepts `HasMinMaxElementR` and `HasMinMaxElementIt` for overload participation.
- Local `Immobile` type and libc++ invalid iterator/range helper types.

## Control Flow
Static assertions reject invalid ranges, sentinels, and non-orderable element types. `test_iterators` checks expected min/max iterator offsets for empty, singleton, ordered, reversed, and duplicate sequences. Dedicated cases cover borrowed ranges, reversed comparator, projections, immobile elements, dangling result for temporary ranges, member-pointer projection via `std::invoke`, leftmost-min/rightmost-max tie behavior, empty arrays, ascending sequences, and descending sequences. `main` executes runtime and constexpr paths.

## Dependencies
The file includes `<algorithm>`, `<array>`, `<functional>`, `<ranges>`, plus libc++ `almost_satisfies_types.h` and `test_iterators.h`.

## Integration Points
It protects the ranges min/max element search implementation and result struct type aliases in libc++.

## Risks
The algorithm must return the first minimum and last maximum among equivalent values. Projection count checks for dangling temporary ranges are strict. Empty-range behavior must return both iterators equal to begin.

## Test/Build Signals
Compile-time concept probes and `static_assert(test())` catch API and constexpr regressions. Runtime assertions validate exact iterator identities and projected comparison behavior.
