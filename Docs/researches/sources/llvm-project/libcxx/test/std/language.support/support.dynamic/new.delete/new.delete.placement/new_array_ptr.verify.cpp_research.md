# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/new.delete/new.delete.placement/new_array_ptr.verify.cpp

## Purpose
This file provides negative warning coverage for ignored placement array-new return values. The file calls placement `operator new[]` on a buffer and expects a nodiscard warning when the returned pointer is ignored.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `operator new`, `operator new[]`.
The declared include surface is `<new>`.

## Control Flow
The test is organized around `f`. The file is compile-only or helper-only, so instantiation/diagnostics are the primary control flow.
Key checks are expressed through assertions or expected diagnostics such as `::operator new[](4, buffer); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`.

## Dependencies
standard headers `<new>`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Expected diagnostic wording/counts are brittle against compiler diagnostic changes even when the library behavior remains correct. Replacement allocation tests are sensitive to compiler/runtime fallback behavior, sanitizer interception, and platform ABI rules.

## Test/Build Signals
verify test expecting compiler diagnostics lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 1 checked lines, including `::operator new[](4, buffer); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`
