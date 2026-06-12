# Research: sources/llvm-project/libcxx/test/std/language.support/cmp/cmp.alg/strong_order.pass.cpp

## Purpose
This file provides runtime and constexpr coverage for the C++20 `std::strong_order` customization-point object. The tests first check availability through SFINAE, then exercise integer, pointer, enum, floating-point, NaN, signed-zero, and ADL/customization cases against `std::strong_ordering` results.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::strong_order`, `std::weak_order`, `std::partial_order`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, `std::three_way_comparable`, local `A`, local `B`, local `StrongOrder`, local `C`, local `T`, local `U`, local `F`, local `test_1_1`, local `test_1_2`, local `test_1_3`, local `test_1_4`.
The declared include surface is `<compare>`, `<cassert>`, `<cmath>`, `<iterator> // std::size`, `<limits>`, `<type_traits>`, `<utility>`, `"test_macros.h"`.

## Control Flow
The test is organized around `has_strong_order`, `has_strong_order`, `test_1_1`, `test_1_2`, `test_1_3`, `test_1_4`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `static_assert( has_strong_order(1, 2));`; `static_assert(!has_strong_order(1, (short)2));`; `static_assert(!has_strong_order(1, 2.0));`; `static_assert(!has_strong_order(1.0f, 2.0));`.

## Dependencies
standard headers `<compare>`, `<cassert>`, `<cmath>`, `<iterator> // std::size`, `<limits>`, `<type_traits>`, `<utility>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ C++20 comparison conformance coverage and catches regressions in `<compare>` category types, concepts, traits, and named comparison functions.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Comparison-category tests encode subtle overload resolution and category-conversion rules; broad changes can silently alter overload participation.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 251 checked lines, including `static_assert( has_strong_order(1, 2));` and `static_assert(!has_strong_order(1, (short)2));`
