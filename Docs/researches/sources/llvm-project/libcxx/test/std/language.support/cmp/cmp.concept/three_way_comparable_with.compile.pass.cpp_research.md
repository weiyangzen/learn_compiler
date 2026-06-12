# Research: sources/llvm-project/libcxx/test/std/language.support/cmp/cmp.concept/three_way_comparable_with.compile.pass.cpp

## Purpose
This file provides compile-time coverage for `std::three_way_comparable_with`. The file builds positive and negative type pairs across cv/ref forms, category constraints, deleted operators, pointer relationships, and helper comparison types.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::strong_order`, `std::weak_order`, `std::partial_order`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, `std::three_way_comparable`, `std::three_way_comparable_with`, local `S`, local `SpaceshipNotDeclared`, local `SpaceshipDeleted`, local `SpaceshipWithoutEqualityOperator`, local `EqualityOperatorDeleted`, local `EqualityOperatorOnly`, local `SpaceshipDeclaredEqualityOperatorDeleted`, local `AllInequalityOperators`, local `AllComparisonOperators`, local `AllButOneInequalityOperators`.
The declared include surface is `<compare>`, `<cstddef>`, `"compare_types.h"`, `"test_macros.h"`.

## Control Flow
The test is organized around `check_three_way_comparable_with`. The file is compile-only or helper-only, so instantiation/diagnostics are the primary control flow.
Key checks are expressed through assertions or expected diagnostics such as `static_assert(std::three_way_comparable_with<U, T, Cat> == result);`; `static_assert(std::three_way_comparable_with<T, U const, Cat> == result);`; `static_assert(std::three_way_comparable_with<T const, U const, Cat> == result);`; `static_assert(std::three_way_comparable_with<T, U const&, Cat> == result);`.

## Dependencies
standard headers `<compare>`, `<cstddef>`; local test support `"compare_types.h"`, `"test_macros.h"`

## Integration Points
Integrates with libc++ C++20 comparison conformance coverage and catches regressions in `<compare>` category types, concepts, traits, and named comparison functions.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Comparison-category tests encode subtle overload resolution and category-conversion rules; broad changes can silently alter overload participation.

## Test/Build Signals
compile-only pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 96 checked lines, including `static_assert(std::three_way_comparable_with<U, T, Cat> == result);` and `static_assert(std::three_way_comparable_with<T, U const, Cat> == result);`
