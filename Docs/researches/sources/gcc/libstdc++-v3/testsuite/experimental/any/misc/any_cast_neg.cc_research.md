# Research: sources/gcc/libstdc++-v3/testsuite/experimental/any/misc/any_cast_neg.cc

## Purpose
- Negative compile test that rejects binding a mutable reference result from a `const any`, protecting cv-correctness in `any_cast`.

## Important APIs/Data Structures
- Core `any` APIs: any, any_cast
- Test functions: test01

## Control Flow
- Control flow stops at compilation: the translation unit is accepted only if overload resolution, constraints, and diagnostics match the intended contract.
- Failure is intentional: 2 `dg-error` annotations mark the expressions that must be rejected by the compiler.

## Dependencies
- Direct includes: <experimental/any>
- DejaGnu directives: // { dg-do compile { target c++14 } }; // { dg-error "discards qualifiers" "" { target { *-*-* } } 0 }
- Support code dependency: runtime `any` tests rely on `testsuite_hooks.h`; compile-only tests rely purely on front-end diagnostics and traits.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The test guards the experimental `any` implementation, especially object lifetime, casting rules, RTTI interactions, and exception guarantees expected by higher-level users.

## Risks
- Diagnostic-based tests are brittle if front-end wording or error locations change, even when the underlying semantic rule is still enforced.
- Lifetime and exception-safety tests depend on carefully crafted helper types, so small helper edits can accidentally weaken the intended stress case.

## Test/Build Signals
- Primary harness mode: `compile`.
- Build/target gates: // { dg-do compile { target c++14 } }; // { dg-error "discards qualifiers" "" { target { *-*-* } } 0 }
- Expected diagnostics: 2 annotated compiler errors.
