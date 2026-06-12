# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.relops/three_way.pass.cpp

## Purpose
This libc++ conformance test covers three-way comparison for `std::variant`. It validates ordering by active index, alternative comparison result categories, and valueless-by-exception behavior. It belongs to the listed source slice and focuses on the public standard-library contract rather than implementation internals.

## Important APIs/Data Structures
The important public surface is `std::in_place`, `std::in_place_t`, `std::in_place_type`, `std::in_place_index`, `std::variant`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, `operator=`, `operator==`, `operator<=>`, `operator<`, .... The test data is built from variant alternatives, indexes, and helper comparison/hash types; local scaffolding includes local helper types `variant`, `MakeEmptyT`, `Variant`, `T1`, `T2`, `Order`, `T`, `U`, `HasSimpleOrdering`, `HasOnlySpaceship`, `HasFullOrdering`; helper functions `MakeEmptyT`, `assert`, `makeEmpty`, `v2`, `test_empty`, `test_with_types`, `v1`, `test_three_way`, `static_assert`. These declarations are conformance probes, not reusable production APIs.

## Control Flow
Control flow is simple conformance-test flow: `main` runs the focused scenarios and returns zero after assertions pass. The assertions and template checks are organized as independent scenarios so a failure points at one overload family or trait requirement.

## Dependencies
Standard and test dependencies are `<cassert>`, `<limits>`, `<type_traits>`, `<utility>`, `<variant>`, `"test_macros.h"`, `"test_comparisons.h"`. Test-support headers provide macros/archetypes through `test_macros.h`, `test_comparisons.h`. Lit metadata: UNSUPPORTED: c++03, c++11, c++14, c++17.

## Integration Points
It integrates with libc++ `<variant>` conformance and exercises the same public contracts used by optional-like access, visitation clients, hashing, comparisons, and metaprogramming traits. The file contributes one narrow signal under `sources/llvm-project/libcxx/test/std/utilities/variant/variant.relops` and should be interpreted together with neighboring pass/verify tests for the same standard subclause.

## Risks
Variant comparison risks include valueless ordering, active-index ordering, alternative comparison constraints, and comparison-category propagation. Over-accepting non-boolean-testable results creates hard-to-debug template failures downstream.

## Test/Build Signals
Test kind: runtime/constexpr `.pass.cpp` test. Lit gates: UNSUPPORTED: c++03, c++11, c++14, c++17. Signal strength: 13 static assertion(s) and 17 runtime/assert-macro check(s) detected; source size is 194 line(s).
