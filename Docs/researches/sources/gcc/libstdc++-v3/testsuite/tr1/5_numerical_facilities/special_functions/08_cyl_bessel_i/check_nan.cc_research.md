# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/08_cyl_bessel_i/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for the TR1 modified cylindrical Bessel function of the first kind, `cyl_bessel_i`.

## Important APIs/Data Structures
- `std::tr1::cyl_bessel_i`, `cyl_bessel_if`, and `cyl_bessel_il`
- `std::numeric_limits<...>::quiet_NaN()`
- `std::tr1::isnan<T>`
- `VERIFY`

## Control Flow
- `test01` passes NaN in the `x` parameter while keeping the order `nu` finite at zero.
- `test02` passes NaN in the order parameter `nu` while keeping `x` finite at one.
- Each subtest exercises float, double, and long double overloads and requires NaN outputs.
- `main` runs both subtests.

## Dependencies
- `<tr1/cmath>`
- `<testsuite_hooks.h>`

## Integration Points
- This file is the exceptional-input coverage for the TR1 Bessel-I API.
- The `dg-prune-output` directive shows awareness of platform-specific precision warnings from dependent math routines such as `tgammal`.

## Risks
- Only NaN handling is checked; finite edge cases, negative arguments, and large-order stability are out of scope.
- Warning pruning can hide noisy but potentially informative toolchain messages if they evolve beyond the expected text.

## Test/Build Signals
- `dg-require-c-std` and `dg-add-options ieee` require IEEE-capable floating point.
- `dg-prune-output ".*warning: tgammal has lower than advertised precision"` suppresses a known warning so it does not contaminate test results.
- Runtime `VERIFY` failures indicate incorrect NaN propagation.
