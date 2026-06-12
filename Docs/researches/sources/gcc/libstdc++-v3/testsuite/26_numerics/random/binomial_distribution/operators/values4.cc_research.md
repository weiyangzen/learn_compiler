# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/binomial_distribution/operators/values4.cc

## Purpose
- This file is a libstdc++ testsuite case for `std::binomial_distribution`. It adds a fourth parameter regime for value-distribution testing. It also serves as regression coverage for defect or bug IDs 57674.

## Important APIs/Data Structures
- Primary headers under test: <random>, <functional>.
- Key standard-library symbols exercised: std::mt19937, std::binomial_distribution, std::bind.
- Testsuite helper dependencies: <testsuite_random.h>.

## Control Flow
- The runtime path is linear: `main` dispatches test01, and those helpers perform the assertions. The observable signal comes from 0 `VERIFY` checks, 0 `static_assert`s, and 0 `EXPECT_*` checks.

## Dependencies
- Direct includes: <random>, <functional>, <testsuite_random.h>.
- DejaGNU directives: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }, // { dg-require-cmath "" }.

## Integration Points
- Uses `testsuite_random.h` helpers such as PDF checkers or distribution drivers, tying the file to the shared random-validation infrastructure.

## Risks
- Distribution-value tests trade depth for runtime cost and can expose target-specific performance or numerical-stability issues.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-do run { target c++11 } }, // { dg-require-cstdint "" }, // { dg-require-cmath "" }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test01, main.
