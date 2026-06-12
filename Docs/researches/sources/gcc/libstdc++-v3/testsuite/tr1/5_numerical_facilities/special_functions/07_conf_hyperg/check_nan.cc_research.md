# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/07_conf_hyperg/check_nan.cc

## Purpose
This runtime test checks NaN propagation for the TR1 confluent hypergeometric function `conf_hyperg`.

## Important APIs/Data Structures
- `std::tr1::conf_hyperg`, `conf_hypergf`, and `conf_hypergl`
- `std::numeric_limits<...>::quiet_NaN()`
- `std::tr1::isnan<T>`
- `VERIFY`

## Control Flow
- `test01` injects NaN into parameter `a` while keeping `c` and `x` finite.
- `test02` injects NaN into parameter `c`.
- `test03` injects NaN into parameter `x`.
- Each subtest exercises float, double, and long double overload families and requires NaN outputs in every case.
- `main` runs all three subtests.

## Dependencies
- `<tr1/cmath>`
- `<testsuite_hooks.h>`

## Integration Points
- This file is the exceptional-input companion to the much larger value-grid test for `conf_hyperg`.
- It verifies consistent NaN semantics across all three parameter positions.

## Risks
- The test does not explore infinities, cancellation-heavy finite values, or singular `c` regions.
- It assumes IEEE support and quiet-NaN availability.

## Test/Build Signals
- `dg-require-c-std` and `dg-add-options ieee` mark the IEEE dependency explicitly.
- Runtime `VERIFY` failures are the regression signal.
