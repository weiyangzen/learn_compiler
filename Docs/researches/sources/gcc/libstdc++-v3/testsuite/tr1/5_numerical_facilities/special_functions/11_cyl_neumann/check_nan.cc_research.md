# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/11_cyl_neumann/check_nan.cc

## Purpose
This file checks NaN propagation for cylindrical Neumann functions. It ensures that NaN in the argument or in the order remains NaN at the API boundary.

## Important APIs/Data Structures
The APIs exercised are `std::tr1::cyl_neumann`, `std::tr1::cyl_neumannf`, `std::tr1::cyl_neumannl`, and `std::tr1::isnan`. Exceptional inputs come from `std::numeric_limits<T>::quiet_NaN()`.

## Control Flow
`test01` uses finite order with NaN `x`, while `test02` uses finite `x` with NaN order. Both tests compute results for all overload families and assert `isnan` on each one before `main` runs them in order.

## Dependencies
It includes `<tr1/cmath>` and `<testsuite_hooks.h>`, and uses DejaGnu IEEE options plus warning pruning for a known `tgammal` message. The file depends on conventional IEEE quiet-NaN support.

## Integration Points
This is the exceptional-input semantic test for the TR1 Neumann implementation. It complements the numeric comparison file and the compile-only checks in the same directory.

## Risks
The test is narrow by design: infinities, poles at zero, and error-reporting mechanisms are not covered. It also does not probe target-specific differences in floating-point exceptions beyond straightforward NaN return values.

## Test/Build Signals
The file runs under `dg-add-options ieee` and requires a C standard library. A successful run means both NaN-origin scenarios produce NaN for float, double, and long double APIs.
