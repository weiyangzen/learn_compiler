# Research: sources/gcc/libstdc++-v3/testsuite/experimental/any/misc/swap.cc

## Purpose
- Checks `any::swap` and free `swap(any, any)` semantics for payload exchange and empty-state preservation.

## Important APIs/Data Structures
- Core `any` APIs: any
- Test functions: test01, main

## Control Flow
- `main` drives the scenario by calling test01 in sequence.
- Runtime validation is assertion-driven, with 2 `VERIFY` checks guarding the expected states and values.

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
- Runtime assertion density: 2 `VERIFY` checks.
