# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/binomial_distribution/operators/values.cc

## Purpose
- This file is a libstdc++ testsuite case for `std::binomial_distribution`. It checks generated values statistically or deterministically against the expected distribution semantics.

## Important APIs/Data Structures
- Primary headers under test: <random>, <functional>.
- Key standard-library symbols exercised: std::mt19937, std::binomial_distribution, std::bind.
- Testsuite helper dependencies: <testsuite_random.h>.

## Control Flow
- The runtime path is linear: `main` dispatches test01, and those helpers perform the assertions. The observable signal comes from 0 `VERIFY` checks, 0 `static_assert`s, and 0 `EXPECT_*` checks.

## Dependencies
- Direct includes: <random>, <functional>, <testsuite_random.h>.
- DejaGNU directives: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }, // { dg-require-cmath "" }, // { dg-additional-options "-DSIMULATOR_TEST" { target simulator } }.
- Compile-time macro gates visible in the file: SIMULATOR_TEST.

## Integration Points
- Uses `testsuite_random.h` helpers such as PDF checkers or distribution drivers, tying the file to the shared random-validation infrastructure.
- Includes simulator-specific throttling, which shows it is expected to run in constrained target environments as part of the wider testsuite matrix.

## Risks
- Distribution-value tests trade depth for runtime cost and can expose target-specific performance or numerical-stability issues.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }, // { dg-require-cmath "" }, // { dg-additional-options "-DSIMULATOR_TEST" { target simulator } }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test01, main.
