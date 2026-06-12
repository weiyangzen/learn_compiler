# Research: sources/gcc/libstdc++-v3/testsuite/ext/verify_neg.cc

## Purpose
- This negative test validates the `VERIFY` macro contract itself by feeding it expressions that should be rejected at compile time, ensuring the macro enforces boolean-test semantics instead of silently accepting arbitrary expressions.

## Important APIs/Data Structures
- `VERIFY(...)` assertions from `testsuite_hooks.h`
- assertion expressions that compare observed values to expected stream, container, or conversion state

## Control Flow
- The file is compile- or link-oriented and relies on declarations/instantiations in namespace scope rather than a runtime driver.
- The file first demonstrates acceptable `VERIFY` uses and then intentionally invokes the macro with ill-formed arguments so DejaGnu can match the diagnostics.
- The file contains 5 `VERIFY` checks, so most behavioral validation happens through direct boolean assertions rather than golden-file output.

## Dependencies
- Direct headers: `<testsuite_hooks.h>`
- Harness directives: `// { dg-do compile { target c++11 } }`; `VERIFY(1, 2); // { dg-error "in expansion of macro" }`; `// { dg-error "compound expression in functional cast" "" { target *-*-* } 0 }`; `VERIFY( E::E0 ); // { dg-error "could not convert" }`; `VERIFY( x ); // { dg-error "in expansion of macro" }`; `// { dg-error "invalid cast .* to type 'bool'" "" { target *-*-* } 0 }`
- Depends on libstdc++ testsuite assertion macros from `testsuite_hooks.h`.

## Integration Points
- Protects the testsuite infrastructure itself by ensuring the assertion macro rejects bad call sites.

## Risks
- Because it tests diagnostics, harmless-looking macro or compiler wording changes can invalidate the expected errors.

## Test/Build Signals
- Primary mode: `// { dg-do compile { target c++11 } }`
- Contains 5 runtime `VERIFY` assertions.
- Expected diagnostics are part of the pass criteria via `dg-error` directives.
- Requires C++11 support for compilation or execution.
