# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/nothrow_t.verify.cpp

## Purpose
This file provides negative compile coverage for explicit `std::nothrow_t` construction. The file returns `{}` from a function returning `std::nothrow_t` and expects copy-initialization to fail because the constructor is explicit.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::nothrow_t`, `std::nothrow`, local `nothrow_t`.
The declared include surface is `<new>`.

## Control Flow
The file is a verify test: control flow is intentionally secondary to triggering the annotated compiler diagnostics.
Key checks are expressed through assertions or expected diagnostics such as `std::nothrow_t f() { return {}; } // expected-error 1 {{chosen constructor is explicit in copy-initialization}}`.

## Dependencies
standard headers `<new>`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Expected diagnostic wording/counts are brittle against compiler diagnostic changes even when the library behavior remains correct.

## Test/Build Signals
verify test expecting compiler diagnostics lit annotations: `// UNSUPPORTED: c++03` assertion/diagnostic signals: 1 checked lines, including `std::nothrow_t f() { return {}; } // expected-error 1 {{chosen constructor is explicit in copy-initialization}}`
