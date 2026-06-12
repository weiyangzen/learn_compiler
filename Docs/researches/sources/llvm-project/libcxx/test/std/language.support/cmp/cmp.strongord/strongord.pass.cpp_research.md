# Research: sources/llvm-project/libcxx/test/std/language.support/cmp/cmp.strongord/strongord.pass.cpp

## Purpose
This file provides behavioral coverage for `std::strong_ordering`. The test checks static category members, comparison signatures, zero comparisons, conversions to weaker categories, and constexpr behavior.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::strong_order`, `std::weak_order`, `std::partial_order`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, local `strong_ordering`, local `test_static_members`, local `test_signatures`, local `test_equality`, local `test_conversion`, local `test_constexpr`.
The declared include surface is `<compare>`, `<type_traits>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `test_static_members`, `test_signatures`, `test_equality`, `test_conversion`, `test_constexpr`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `ASSERT_NOEXCEPT(Eq == 0);`; `ASSERT_NOEXCEPT(0 == Eq);`; `ASSERT_NOEXCEPT(Eq != 0);`; `ASSERT_NOEXCEPT(0 != Eq);`.

## Dependencies
standard headers `<compare>`, `<type_traits>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ C++20 comparison conformance coverage and catches regressions in `<compare>` category types, concepts, traits, and named comparison functions.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Comparison-category tests encode subtle overload resolution and category-conversion rules; broad changes can silently alter overload participation.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 53 checked lines, including `ASSERT_NOEXCEPT(Eq == 0);` and `ASSERT_NOEXCEPT(0 == Eq);`
