# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.intersection/ranges_set_intersection.pass.cpp

## Purpose
This C++20 test validates `std::ranges::set_intersection` iterator/sentinel and range overloads. It checks constraints, result object fields, iterator/output category coverage, duplicate/stability rules, custom comparators, projections, copied-once behavior, dangling returns, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::set_intersection` returning `set_intersection_result<I1, I2, O>`.
- Concepts `HasSetIntersectionIter` and `HasSetIntersectionRange`.
- Helpers `testSetIntersectionImpl`, `testImpl`, and iterator permutation dispatchers.
- Test types `MoveOnly`, `TracedCopy`, `IntAndOrder`, `Data`, and `ConvertibleToBool`.

## Control Flow
Static assertions reject invalid input iterators/ranges, invalid sentinels, non-incrementable outputs, and non-mergeable combinations. The main helper matrix tests range size differences, equal ranges, supersets, disjoint ranges, duplicates, empty ranges, and non-borrowed first ranges returning `dangling`. Later sections validate copied-once outputs, stable copying of the first `min(m,n)` equivalent elements from the first range, lambda and member-pointer comparators, projections and member projections, and bool-convertible comparator results. `runAllIteratorPermutationsTests` expands input/output iterator combinations with smaller constexpr assertions.

## Dependencies
Uses `<algorithm>`, `<array>`, `<concepts>`, `<cstddef>`, `<ranges>`, and libc++ helper headers for malformed types, move-only objects, iterators, and sortable utilities.

## Integration Points
This file is the main ranges set-intersection behavioral and constraint test for libc++.

## Risks
The result object must report both consumed input iterators and the output iterator. Stability is defined from the first range, so reversing sources would change expected `order` values. Full constexpr iterator matrices are split due to step limits.

## Test/Build Signals
Compile-time concept assertions and `static_assert(test())` validate API and constexpr support. Runtime assertions validate output, result positions, and copy behavior.
