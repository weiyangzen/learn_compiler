# Research: sources/llvm-project/libcxx/test/std/utilities/utility/pairs/pairs.spec/three_way_comparison.pass.cpp

## Purpose
This libc++ conformance test covers three-way comparison for `std::pair`. It verifies lexicographic `<=>` result categories and fallback comparison behavior for pair elements. It belongs to the listed source slice and focuses on the public standard-library contract rather than implementation internals.

## Important APIs/Data Structures
The important public surface is `std::pair`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, `operator=`, `operator==`, `operator<=>`, `operator<`, `operator>`, `operator<=`. The test data is built from pair elements, tuple-like sources, and archetype helper objects; local scaffolding includes local helper types `T1`, `T2`, `pair`, `U1`, `U2`, `T`, `U`, `NoSpaceship`, `NoRelative`, `NoLessThan`; helper functions `test`, `ASSERT_SAME_TYPE`, `assert`, `static_assert`, `if`. These declarations are conformance probes, not reusable production APIs.

## Control Flow
Control flow is simple conformance-test flow: a `constexpr bool test()` builds representative cases and is usually checked both by a runtime call and `static_assert(test())`; `main` runs the focused scenarios and returns zero after assertions pass. The assertions and template checks are organized as independent scenarios so a failure points at one overload family or trait requirement.

## Dependencies
Standard and test dependencies are `<cassert>`, `<compare>`, `<limits>`, `<type_traits>`, `<utility>`, `<string>`, `"test_macros.h"`. Test-support headers provide macros/archetypes through `test_macros.h`. Lit metadata: UNSUPPORTED: c++03, c++11, c++14, c++17.

## Integration Points
It integrates with libc++ `<utility>` pair conformance and indirectly with tuple-like protocols, structured bindings, ranges pair-like support, and generic comparison/swap algorithms. The file contributes one narrow signal under `sources/llvm-project/libcxx/test/std/utilities/utility/pairs/pairs.spec` and should be interpreted together with neighboring pass/verify tests for the same standard subclause.

## Risks
These tests guard non-member APIs where ADL, constrained operators, and comparison category propagation are easy to regress. Incorrect lexicographic ordering or swap enablement changes user-visible semantics without changing pair storage.

## Test/Build Signals
Test kind: runtime/constexpr `.pass.cpp` test. Lit gates: UNSUPPORTED: c++03, c++11, c++14, c++17. Signal strength: 8 static assertion(s) and 30 runtime/assert-macro check(s) detected; source size is 140 line(s).
