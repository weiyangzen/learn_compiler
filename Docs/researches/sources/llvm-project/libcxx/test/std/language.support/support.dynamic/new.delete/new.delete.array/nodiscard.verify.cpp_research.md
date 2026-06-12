# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.array/nodiscard.verify.cpp

## Purpose
This file provides negative warning coverage for ignored `array new` allocation results. The file calls allocation functions without using their return values and expects nodiscard diagnostics for the relevant overloads.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::align_val_t`, `std::nothrow_t`, `std::nothrow`, `operator new`, `operator new[]`.
The declared include surface is `<new>`, `"test_macros.h"`.

## Control Flow
The test is organized around `f`. The file is compile-only or helper-only, so instantiation/diagnostics are the primary control flow.
Key checks are expressed through assertions or expected diagnostics such as `::operator new[](4); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `::operator new[](4, std::nothrow); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `::operator new[](4, std::align_val_t{4}); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`; `::operator new[](4, std::align_val_t{4}, std::nothrow); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`.

## Dependencies
standard headers `<new>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Expected diagnostic wording/counts are brittle against compiler diagnostic changes even when the library behavior remains correct. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
verify test expecting compiler diagnostics lit annotations: `// UNSUPPORTED: c++03`; `// UNSUPPORTED: (c++11 || c++14 || c++17) && !stdlib=libc++`; `// XFAIL: target={{.+}}-zos{{.*}}` assertion/diagnostic signals: 4 checked lines, including `::operator new[](4); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}` and `::operator new[](4, std::nothrow); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`
