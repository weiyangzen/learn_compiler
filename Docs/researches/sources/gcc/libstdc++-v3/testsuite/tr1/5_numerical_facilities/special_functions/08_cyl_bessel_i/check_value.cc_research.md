# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/08_cyl_bessel_i/check_value.cc

## Purpose
This is the runtime accuracy test for `std::tr1::cyl_bessel_i` when TR1 special math functions are enabled. It checks the implementation against precomputed reference tables and acts as a regression guard for both small and very large order/value combinations.

## Important APIs/Data Structures
The core API under test is `std::tr1::cyl_bessel_i(nu, x)` from `<tr1/cmath>`. The file stores expected outputs in `testcase_cyl_bessel_i<double>` arrays `data007` through `data026`, each record carrying `{ f0, nu, x, 0.0 }`, with matching `tolerNNN` constants and a templated `test` helper.

## Control Flow
`main` calls `test` once per dataset. `test` iterates the table, computes the current library result, tracks `max_abs_diff` and `max_abs_frac`, skips fractional-error updates when either operand is close to machine epsilon, and ends with `VERIFY(max_abs_frac < toler)`.

## Dependencies
It depends on `<limits>`, `<tr1/cmath>`, `<specfun_testcase.h>`, and either `<testsuite_hooks.h>` or the local debug-only `VERIFY` shim that prints `max_abs_frac`. The generated comments identify GNU Scientific Library reference values.

## Integration Points
This file plugs into the libstdc++ TR1 special-functions testsuite through DejaGnu directives and the opt-in macro `__STDCPP_WANT_MATH_SPEC_FUNCS__`. It validates the double-precision entry point that backs the library's exposed Bessel-I interface.

## Risks
Although `test` is templated, the file only instantiates it with `double`, so float and long double accuracy are not exercised here. The final assertion is purely relative-error based for non-near-zero outputs, which means absolute error around zeros is observed internally but not directly asserted, and the largest generated tables already show extremely large magnitudes plus `inf` variance in the comments.

## Test/Build Signals
DejaGnu marks this as `dg-do run` for `target c++11` and adds `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`. The file executes 20 datasets (`data007` to `data026`), each with 21 samples, and the tolerances range from about `2.5e-13` up to `2.5e-11`.
