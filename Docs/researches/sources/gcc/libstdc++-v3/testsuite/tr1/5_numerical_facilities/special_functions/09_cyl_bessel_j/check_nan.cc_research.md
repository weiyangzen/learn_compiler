# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/09_cyl_bessel_j/check_nan.cc

## Purpose
This file verifies NaN propagation for cylindrical Bessel J. It makes sure the implementation returns NaN when either the argument `x` or the order `nu` is NaN.

## Important APIs/Data Structures
The file exercises `std::tr1::cyl_bessel_j`, `std::tr1::cyl_bessel_jf`, `std::tr1::cyl_bessel_jl`, and `std::tr1::isnan`. Inputs come from `std::numeric_limits<T>::quiet_NaN()` for all three floating-point types.

## Control Flow
`test01` keeps the order finite and passes NaN as `x`; `test02` does the opposite. Each test computes five results and immediately asserts `isnan` on every one, and `main` runs both tests sequentially.

## Dependencies
It depends on `<tr1/cmath>`, `<testsuite_hooks.h>`, and IEEE-oriented DejaGnu options. The file also prunes a known `tgammal` precision warning from the test output so expected noise does not count as failure.

## Integration Points
This is the semantic edge-case companion to the compile-only and value-comparison Bessel-J tests. It checks that libstdc++ honors standard floating-point exceptional-value behavior across the float, double, and long double entry points.

## Risks
The file only tests NaN inputs, not infinities, signed zeros, domain errors, or platform-specific floating-point exception flags. It also assumes the target honors IEEE NaN semantics closely enough for `quiet_NaN()` and `isnan` to be meaningful.

## Test/Build Signals
DejaGnu requires a C standard library, adds `ieee` options, and marks the known warning for pruning. A passing run means both NaN-origin tests succeed for all overload families.
