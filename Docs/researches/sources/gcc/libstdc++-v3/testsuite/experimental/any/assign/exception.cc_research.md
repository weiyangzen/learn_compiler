# Research: sources/gcc/libstdc++-v3/testsuite/experimental/any/assign/exception.cc

## Purpose
- Verifies the strong exception-safety story for `any` assignment by injecting throwing copy constructors and ensuring the original payload survives failure.

## Important APIs/Data Structures
- Core `any` APIs: any, any_cast
- Local payload/helper types: Bad, Bad2, Good
- Test functions: main

## Control Flow
- A small `main` function acts as the single harness entry point for the assertions in this file.
- Runtime validation is assertion-driven, with 4 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/any>, <testsuite_hooks.h>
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
- Runtime assertion density: 4 `VERIFY` checks.
