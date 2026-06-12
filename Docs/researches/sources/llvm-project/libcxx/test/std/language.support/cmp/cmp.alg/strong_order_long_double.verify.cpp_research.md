# Research: sources/llvm-project/libcxx/test/std/language.support/cmp/cmp.alg/strong_order_long_double.verify.cpp

## Purpose
This file provides negative compile coverage for `std::strong_order` on `long double`. The file intentionally forms a `std::strong_order(ld, ld)` call and expects libc++ to reject it with the implementation diagnostic for unsupported floating-point ordering.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::strong_order`, local `T`.
The declared include surface is `<compare>`, `"test_macros.h"`.

## Control Flow
The test is organized around `f`. The file is compile-only or helper-only, so instantiation/diagnostics are the primary control flow.
Key checks are expressed through assertions or expected diagnostics such as `(void)ld; // expected-no-diagnostics`; `(void)std::strong_order(ld, ld); // expected-error@*:* {{std::strong_order is unimplemented for this floating-point type}}`.

## Dependencies
standard headers `<compare>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ C++20 comparison conformance coverage and catches regressions in `<compare>` category types, concepts, traits, and named comparison functions.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Expected diagnostic wording/counts are brittle against compiler diagnostic changes even when the library behavior remains correct. Comparison-category tests encode subtle overload resolution and category-conversion rules; broad changes can silently alter overload participation.

## Test/Build Signals
verify test expecting compiler diagnostics lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 2 checked lines, including `(void)ld; // expected-no-diagnostics` and `(void)std::strong_order(ld, ld); // expected-error@*:* {{std::strong_order is unimplemented for this floating-point type}}`
