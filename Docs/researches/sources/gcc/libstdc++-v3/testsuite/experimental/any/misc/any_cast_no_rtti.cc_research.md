# Research: sources/gcc/libstdc++-v3/testsuite/experimental/any/misc/any_cast_no_rtti.cc

## Purpose
- Confirms that the pointer and exception-based `any_cast` APIs continue to work in a `-fno-rtti` configuration.

## Important APIs/Data Structures
- Core `any` APIs: any, any_cast, bad_any_cast
- Test functions: test01, main

## Control Flow
- `main` drives the scenario by calling test01 in sequence.
- Runtime validation is assertion-driven, with 4 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/any>, <string>, <cstring>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-options "-fno-rtti" }; // { dg-do run { target c++14 } }
- Support code dependency: runtime `any` tests rely on `testsuite_hooks.h`; compile-only tests rely purely on front-end diagnostics and traits.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The test guards the experimental `any` implementation, especially object lifetime, casting rules, RTTI interactions, and exception guarantees expected by higher-level users.

## Risks
- Lifetime and exception-safety tests depend on carefully crafted helper types, so small helper edits can accidentally weaken the intended stress case.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-options "-fno-rtti" }; // { dg-do run { target c++14 } }
- Runtime assertion density: 4 `VERIFY` checks.
