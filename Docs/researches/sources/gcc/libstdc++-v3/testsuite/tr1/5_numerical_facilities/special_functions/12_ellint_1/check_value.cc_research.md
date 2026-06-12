# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/12_ellint_1/check_value.cc

## Purpose
This is the runtime accuracy test for `std::tr1::ellint_1`, the incomplete elliptic integral of the first kind. It validates the implementation against precomputed reference values across symmetric negative and positive modulus sweeps.

## Important APIs/Data Structures
The file tests `std::tr1::ellint_1(k, phi)`. Reference values are held in `testcase_ellint_1<double>` arrays `data001` through `data019`, each with 10 samples and a corresponding `tolerNNN`, and evaluated through a templated `test` helper.

## Control Flow
`main` dispatches every dataset to `test`. The helper loops over the records, computes the current library value, tracks maximum absolute and relative differences, skips near-zero relative comparisons via a `10 * epsilon` threshold, and ends with `VERIFY(max_abs_frac < toler)`.

## Dependencies
It uses `<limits>`, `<tr1/cmath>`, `<specfun_testcase.h>`, and `testsuite_hooks.h` unless `__TEST_DEBUG` selects the local iostream-based verifier. Unlike the Bessel files, the generated comments label the reference values as `f_Boost`, indicating Boost-produced baseline data.

## Integration Points
This file is the primary numeric regression test for the TR1 first-kind elliptic integral implementation. It works with the NaN and compile-only tests to cover correctness, exceptional behavior, and header exposure.

## Risks
Only double precision is compared numerically. The sweep is dense in `k` from about `-0.9` to `0.9` and in `phi` from `0` to `pi/2`, but it does not explore more extreme amplitudes, values near singular limits, or full-period continuation behavior.

## Test/Build Signals
The file is a `dg-do run` C++11 test with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`. It executes 19 datasets of 10 samples each, and every listed tolerance is `2.5e-13`.
