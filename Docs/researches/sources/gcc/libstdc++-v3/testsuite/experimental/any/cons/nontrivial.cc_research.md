# Research: sources/gcc/libstdc++-v3/testsuite/experimental/any/cons/nontrivial.cc

## Purpose
- Uses a location-aware nontrivial payload type to verify that `any` preserves object identity and lifetime expectations across moves and copies.

## Important APIs/Data Structures
- Core `any` APIs: any
- Local payload/helper types: LocationAware
- Test functions: test01, test02, test03, main

## Control Flow
- `main` drives the scenario by calling test01, test02, test03 in sequence.
- Most validation is embedded in 2 `static_assert` checks, so success is equivalent to the compiler accepting the trait or constraint result.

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
- Runtime assertion density: 1 `VERIFY` checks.
- Compile-time assertion density: 2 `static_assert` checks.
