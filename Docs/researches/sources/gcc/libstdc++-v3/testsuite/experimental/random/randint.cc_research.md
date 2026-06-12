# Research: sources/gcc/libstdc++-v3/testsuite/experimental/random/randint.cc

## Purpose
Exercises experimental randint and reseed helpers for bounds correctness, deterministic reseeding, and return-type preservation. The file is concise (59 non-comment lines) and is structured as a narrowly scoped regression/conformance probe rather than a reusable library implementation unit.

## Important APIs/Data Structures
- Primary headers: `experimental/random`, `testsuite_hooks.h`.
- Key routines: `test01`, `test02`, `main`.

## Control Flow
- Execution is anchored by `main`, which either runs helper test functions or consists entirely of compile-time assertions evaluated during translation.
- Supporting helpers partition the checks into focused scenarios: `test01`, `test02`.
- A significant part of the flow may be compile-time only: `static_assert` expressions encode the pass/fail condition without requiring runtime execution.
- Runtime validation uses `VERIFY` from the testsuite hooks, which aborts the dg run when a postcondition or invariant is violated.

## Dependencies
- Direct header dependencies are `experimental/random`, `testsuite_hooks.h`.
- `testsuite_hooks.h` supplies the `VERIFY` macro and the conventional libstdc++ dg runtime assertion behavior.
- The file also depends on dejagnu dg directives for mode selection and target gating: `{ dg-do run { target c++14 } }`; `{ dg-require-cstdint "" }`; `{ dg-require-effective-target random_device }`; `{ dg-require-effective-target tls_runtime }`; `{ dg-add-options tls }`.

## Integration Points
- This file integrates into the libstdc++ testsuite by living under `testsuite/experimental/...`, so its result contributes to conformance/regression coverage for the Library Fundamentals TS implementation.
- Its primary library integration point is the experimental header interface: `experimental/random`.

## Risks
- Runtime checks are typically narrow examples, so a passing result does not guarantee exhaustive coverage across all value categories, allocators, or target ABIs.

## Test/Build Signals
- Dejagnu directives declare how the file is expected to participate: `{ dg-do run { target c++14 } }`; `{ dg-require-cstdint "" }`; `{ dg-require-effective-target random_device }`; `{ dg-require-effective-target tls_runtime }`; `{ dg-add-options tls }`.
- Pass/fail signals come from `VERIFY`, `static_assert`, `assert`, `reseed`, `randint`.
- Extra target requirements such as `random_device`, TLS runtime support, and `cstdint` availability are explicit prerequisites before this test is considered meaningful.
