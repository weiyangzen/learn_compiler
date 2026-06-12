# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/set.symmetric.difference/ranges_set_symmetric_difference.pass.cpp

## Purpose
This C++20 test validates `std::ranges::set_symmetric_difference` iterator/sentinel and range overloads. It checks constraints, result fields, multiset semantics, stability, copy counts, custom comparators, projections, complexity bounds, dangling returns, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::set_symmetric_difference` returning `set_symmetric_difference_result<I1, I2, O>`.
- Concepts `HasSetSymmetricDifferenceIter` and `HasSetSymmetricDifferenceRange`.
- Helpers `testSetSymmetricDifferenceImpl`, `testImpl`, and iterator permutation dispatchers.
- Test types `MoveOnly`, `TracedCopy`, `IntAndOrder`, `Data`, and `CompProjs`.

## Control Flow
Static assertions reject invalid input iterators/ranges, bad sentinels, bad output iterators, and non-mergeable move-only combinations. The main matrix tests shorter/longer ranges, equal ranges, supersets, disjoint ranges, duplicate equal elements, empty ranges, and non-borrowed first ranges returning `dangling`. Later checks verify copied-once outputs, stable retention of unmatched equivalent elements, custom comparator and projection behavior, and comparator/projection count bounds. `main` executes `test`, a constexpr assertion, and the expanded iterator permutation suite with smaller constexpr assertions.

## Dependencies
Includes `<algorithm>`, `<array>`, `<concepts>`, libc++ malformed-type helpers, `MoveOnly.h`, `test_iterators.h`, and `sortable_helpers.h`. It is C++20-only and marked unsupported for a GCC always-inline issue.

## Integration Points
This file is the primary ranges symmetric-difference conformance test for libc++ set algorithms.

## Risks
Symmetric difference duplicate handling is easy to regress because equivalent elements cancel by minimum multiplicity and unmatched excess is preserved. Output size expectations must match multiset semantics exactly.

## Test/Build Signals
Compile-time constraints and constexpr assertions validate API availability. Runtime assertions validate output contents, result iterators, stability, copy behavior, and complexity.
