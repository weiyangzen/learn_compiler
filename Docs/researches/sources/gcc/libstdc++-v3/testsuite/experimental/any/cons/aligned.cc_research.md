# Research: sources/gcc/libstdc++-v3/testsuite/experimental/any/cons/aligned.cc

## Purpose
- Checks whether over-aligned payloads are stored correctly and whether the implementation chooses internal storage only when alignment permits it.

## Important APIs/Data Structures
- Core `any` APIs: any, any_cast
- Local payload/helper types: alignas
- Test functions: stored_internally, test01, main

## Control Flow
- `main` drives the scenario by calling test01 in sequence.
- Runtime validation is assertion-driven, with 2 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/any>, <cstdint>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-do run { target c++14 } }; // { dg-require-cstdint "" }
- Support code dependency: runtime `any` tests rely on `testsuite_hooks.h`; compile-only tests rely purely on front-end diagnostics and traits.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The test guards the experimental `any` implementation, especially object lifetime, casting rules, RTTI interactions, and exception guarantees expected by higher-level users.

## Risks
- Lifetime and exception-safety tests depend on carefully crafted helper types, so small helper edits can accidentally weaken the intended stress case.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-do run { target c++14 } }; // { dg-require-cstdint "" }
- Runtime assertion density: 2 `VERIFY` checks.
