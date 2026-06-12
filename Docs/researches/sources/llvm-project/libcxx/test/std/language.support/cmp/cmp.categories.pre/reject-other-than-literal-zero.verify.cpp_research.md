# Research: sources/llvm-project/libcxx/test/std/language.support/cmp/cmp.categories.pre/reject-other-than-literal-zero.verify.cpp

## Purpose
This file provides negative coverage for comparison category operands that are not literal zero. The test macro attempts each relational/equality/spaceship operator with a nonzero variable and relies on expected diagnostics to prove only the standard-permitted zero comparisons participate.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::strong_order`, `std::weak_order`, `std::partial_order`, `std::strong_ordering`, `std::weak_ordering`, `std::partial_ordering`, local `test_category`.
The declared include surface is `<compare>`, `"test_macros.h"`.

## Control Flow
The test is organized around `test_category`, `f`. The file is compile-only or helper-only, so instantiation/diagnostics are the primary control flow.
Key checks are expressed through assertions or expected diagnostics such as `TEST_FAIL(v, ==); // expected-error 30 {{invalid operands to binary expression}}`; `TEST_FAIL(v, !=); // expected-error 30 {{invalid operands to binary expression}}`; `TEST_FAIL(v, <); // expected-error 30 {{invalid operands to binary expression}}`; `TEST_FAIL(v, <=); // expected-error 30 {{invalid operands to binary expression}}`.

## Dependencies
standard headers `<compare>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ C++20 comparison conformance coverage and catches regressions in `<compare>` category types, concepts, traits, and named comparison functions.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Expected diagnostic wording/counts are brittle against compiler diagnostic changes even when the library behavior remains correct. Comparison-category tests encode subtle overload resolution and category-conversion rules; broad changes can silently alter overload participation.

## Test/Build Signals
verify test expecting compiler diagnostics lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17`; `// ADDITIONAL_COMPILE_FLAGS: -Wzero-as-null-pointer-constant` assertion/diagnostic signals: 7 checked lines, including `TEST_FAIL(v, ==); // expected-error 30 {{invalid operands to binary expression}}` and `TEST_FAIL(v, !=); // expected-error 30 {{invalid operands to binary expression}}`
