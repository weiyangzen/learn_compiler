# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.union/ranges_set_union.pass.cpp

## Purpose
This C++20 test validates `std::ranges::set_union` iterator/sentinel and range overloads. It covers constraints, result structure, multiset union semantics, stability, copy counts, custom comparators, projections, dangling returns, complexity bounds, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::set_union` returning `set_union_result<I1, I2, O>`.
- Concepts `HasSetUnionIter` and `HasSetUnionRange`.
- Helpers `testSetUnionImpl`, `testImpl`, and iterator permutation dispatchers.
- Test types `MoveOnly`, `TracedCopy`, `IntAndOrder`, `Data`, and `CompProjs`.

## Control Flow
Static assertions reject invalid input iterators/ranges, bad sentinels, weakly-incrementable failures, and non-mergeable move-only combinations. The helper matrix tests range length differences, equal ranges, supersets, disjoint ranges, duplicates, empty ranges, and non-borrowed range returns. Later sections verify each output element is copied once, stable ordering for equivalent runs where all first-range elements are kept and excess second-range elements follow, custom comparator and projection behavior, and comparison/projection count bounds. `main` runs both runtime and constexpr checks plus split iterator permutation tests.

## Dependencies
Includes `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<ranges>`, `<utility>`, and libc++ helper headers for malformed types, move-only elements, iterators, and sortable utilities. It is C++20-only and skips a GCC always-inline configuration.

## Integration Points
The file is the primary ranges set-union conformance test for libc++.

## Risks
Multiset union duplicate rules and stability order are subtle: all `m` first-range equivalents are copied, then excess second-range equivalents. Result object fields must be correct for both borrowed and non-borrowed ranges.

## Test/Build Signals
Compile-time concept assertions and `static_assert(test())` check API and constexpr behavior. Runtime assertions validate output, result iterators, stability, copy counts, and complexity.
