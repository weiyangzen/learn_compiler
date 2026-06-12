# Research: sources/gcc/libstdc++-v3/testsuite/experimental/any/assign/self.cc

## Purpose
- Checks self-assignment and self-move assignment of `any`, including lifetime tracking to ensure no double-destruction or state loss.

## Important APIs/Data Structures
- Core `any` APIs: any
- Local payload/helper types: A, X
- Test functions: test01, test02, test03, main

## Control Flow
- `main` drives the scenario by calling test01, test02, test03 in sequence.
- Runtime validation is assertion-driven, with 10 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/any>, <set>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-do run { target c++14 } }
- Support code dependency: runtime `any` tests rely on `testsuite_hooks.h`; compile-only tests rely purely on front-end diagnostics and traits.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The test guards the experimental `any` implementation, especially object lifetime, casting rules, RTTI interactions, and exception guarantees expected by higher-level users.

## Risks
- Lifetime and exception-safety tests depend on carefully crafted helper types, so small helper edits can accidentally weaken the intended stress case.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-do run { target c++14 } }
- Runtime assertion density: 10 `VERIFY` checks.
