# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/10_cyl_bessel_k/check_nan.cc

## Purpose
This file validates NaN propagation for cylindrical modified Bessel K. It checks that NaN in either the order or the argument yields NaN across all overload families.

## Important APIs/Data Structures
The tested APIs are `std::tr1::cyl_bessel_k`, `std::tr1::cyl_bessel_kf`, `std::tr1::cyl_bessel_kl`, and `std::tr1::isnan`. The file uses `std::numeric_limits<T>::quiet_NaN()` to build the exceptional inputs.

## Control Flow
`test01` passes NaN as the `x` argument with finite order zero. `test02` passes NaN as the order with finite `x = 1`, then both tests verify every returned value with `isnan`; `main` runs both.

## Dependencies
It depends on `<tr1/cmath>`, `<testsuite_hooks.h>`, and IEEE-specific DejaGnu options, while pruning a known `tgammal` warning. The file assumes target support for quiet NaNs and consistent `isnan` behavior.

## Integration Points
This is the exceptional-value semantic test for the TR1 Bessel-K implementation. It complements the compile-only interface checks and the large value-table accuracy test in the same directory.

## Risks
Only NaN handling is covered; infinities, poles, sign handling, and domain diagnostics are outside scope. Platform-specific math library quirks could still exist even if these direct NaN paths pass.

## Test/Build Signals
The file requires a C standard library, adds IEEE options, and runs two test cases over float, double, and long double APIs. A pass means every checked result is NaN as expected.
