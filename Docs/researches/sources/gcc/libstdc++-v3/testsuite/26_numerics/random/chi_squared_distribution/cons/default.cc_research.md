# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/chi_squared_distribution/cons/default.cc

## Purpose
- This file is a libstdc++ testsuite case for `std::chi_squared_distribution`. It checks default construction and default state guarantees.

## Important APIs/Data Structures
- Primary headers under test: <random>.
- Key standard-library symbols exercised: std::chi_squared_distribution, std::numeric_limits.
- Testsuite helper dependencies: <testsuite_hooks.h>, <testsuite_common_types.h>.
- GNU helper namespaces referenced: __gnu_test::implicitly_default_constructible.

## Control Flow
- The runtime path is linear: `main` dispatches test01, test02, and those helpers perform the assertions. The observable signal comes from 3 `VERIFY` checks, 0 `static_assert`s, and 0 `EXPECT_*` checks.

## Dependencies
- Direct includes: <random>, <testsuite_hooks.h>, <testsuite_common_types.h>.
- DejaGNU directives: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }.

## Integration Points
- Uses `testsuite_hooks.h` and the `VERIFY` macro, so pass/fail integrates with the normal libstdc++ runtime harness.
- Depends on shared test-only probe types, which lets the test exercise POD, move-only, or otherwise constrained type behavior without custom local scaffolding.

## Risks
- The test is small and targeted, so its main risk is narrow scope: it locks down one contract slice but not adjacent behaviors.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }.
- Assertion surface: `3` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test01, test02, main.
