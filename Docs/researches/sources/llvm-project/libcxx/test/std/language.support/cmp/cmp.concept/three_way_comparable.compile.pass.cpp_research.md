# Research: sources/llvm-project/libcxx/test/std/language.support/cmp/cmp.concept/three_way_comparable.compile.pass.cpp

## Purpose
This file provides compile-time coverage for `std::three_way_comparable`. The file asserts the concept for arithmetic, pointer, reference, and comparison-test helper types, then rejects types with missing, deleted, inaccessible, or category-mismatched operators.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::strong_order`, `std::weak_order`, `std::partial_order`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, `std::three_way_comparable`, local `S`, local `SpaceshipNotDeclared`, local `SpaceshipDeleted`, local `SpaceshipWithoutEqualityOperator`, local `EqualityOperatorDeleted`, local `EqualityOperatorOnly`, local `SpaceshipDeclaredEqualityOperatorDeleted`, local `AllInequalityOperators`, local `AllComparisonOperators`, local `AllButOneInequalityOperators`, local `AllInequalityOperatorsOneDeleted`.
The declared include surface is `<compare>`, `<cstddef>`, `"compare_types.h"`, `"test_macros.h"`.

## Control Flow
The file has minimal executable control flow and mainly serves as a compile/link presence check.
Key checks are expressed through assertions or expected diagnostics such as `static_assert(std::three_way_comparable<int>);`; `static_assert(std::three_way_comparable<double>);`; `static_assert(std::three_way_comparable<void*>);`; `static_assert(std::three_way_comparable<char*>);`.

## Dependencies
standard headers `<compare>`, `<cstddef>`; local test support `"compare_types.h"`, `"test_macros.h"`

## Integration Points
Integrates with libc++ C++20 comparison conformance coverage and catches regressions in `<compare>` category types, concepts, traits, and named comparison functions.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Comparison-category tests encode subtle overload resolution and category-conversion rules; broad changes can silently alter overload participation.

## Test/Build Signals
compile-only pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 96 checked lines, including `static_assert(std::three_way_comparable<int>);` and `static_assert(std::three_way_comparable<double>);`
