# Research: sources/gcc/libstdc++-v3/testsuite/experimental/algorithm/sample-2.cc

## Purpose
- Exercises the RNG-defaulting overload of `std::experimental::sample`, adding target requirements for `random_device` and TLS-backed state.

## Important APIs/Data Structures
- Experimental algorithm APIs: sample
- Iterator scaffolding: `__gnu_test::test_container`, input/output/forward iterator wrappers
- Randomness inputs: explicit `std::mt19937` or the TS default RNG path, depending on the overload under test
- Test functions: test01, test02, test03, test04, main

## Control Flow
- `main` drives the scenario by calling test01, test02, test03, test04 in sequence.
- Runtime validation is assertion-driven, with 8 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/algorithm>, <algorithm>, <testsuite_hooks.h>, <testsuite_iterators.h>
- DejaGnu directives: // { dg-do run { target c++14 } }; // { dg-require-cstdint "" }; // { dg-require-effective-target random_device }; // { dg-require-effective-target tls_runtime }; // { dg-add-options tls }
- Support code dependency: iterator-wrapper tests rely on `testsuite_iterators.h` and assertion helpers from `testsuite_hooks.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The test couples experimental algorithm headers with testsuite iterator adapters to verify interfaces before they graduate into the standard library proper.

## Risks
- Randomized tests avoid pinning an exact order, so they can miss subtle distribution or quality regressions as long as uniqueness/count checks still pass.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-do run { target c++14 } }; // { dg-require-cstdint "" }; // { dg-require-effective-target random_device }; // { dg-require-effective-target tls_runtime }; // { dg-add-options tls }
- Runtime assertion density: 8 `VERIFY` checks.
