# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/10_cyl_bessel_k/check_value.cc

## Purpose
This is the numeric regression test for `std::tr1::cyl_bessel_k`. It compares libstdc++ output against precomputed reference values over moderate and very large orders where the function spans enormous dynamic range.

## Important APIs/Data Structures
The tested API is `std::tr1::cyl_bessel_k(nu, x)`. Expected outputs live in `testcase_cyl_bessel_k<double>` arrays `data007` through `data028`, each paired with a `tolerNNN`, and evaluated by a shared templated `test` routine.

## Control Flow
`main` calls `test` for every dataset. The helper loops over each table entry, computes the current value, tracks absolute and relative maxima, suppresses relative-error updates near machine epsilon, and asserts `max_abs_frac < toler` at the end.

## Dependencies
It uses `<limits>`, `<tr1/cmath>`, `<specfun_testcase.h>`, and either `<testsuite_hooks.h>` or the debug `VERIFY` replacement. The header comments attribute the reference values to GNU Scientific Library.

## Integration Points
This file is the central runtime accuracy check for the TR1 Bessel-K implementation in libstdc++. It is paired with NaN handling, header compile checks, and the `__airy` regression that covers an internal helper relevant to special-function support.

## Risks
Only double precision is numerically exercised. The tables include extremely large magnitudes, underflow-scale results, and comment blocks with `inf` variance/stddev for some high-order cases, so this is sensitive to target math-library stability and may still miss absolute-error problems near tiny results because the assertion is relative-error oriented.

## Test/Build Signals
DejaGnu runs this under C++11 with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`. The file executes 22 datasets (`data007` to `data028`), mostly with 20 samples each, and tolerances are generally `2.5e-13` with a few looser cases up to `5.0e-12`.
