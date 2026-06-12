# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/11_cyl_neumann/check_value.cc

## Purpose
This is the accuracy regression test for `std::tr1::cyl_neumann`. It validates the implementation against reference tables over common orders, very large orders, and a high-argument oscillatory range.

## Important APIs/Data Structures
The central API is `std::tr1::cyl_neumann(nu, x)`. Expected values are stored in `testcase_cyl_neumann<double>` arrays `data007` through `data029`, each with a matching `tolerNNN`, and a templated `test` helper performs the comparisons.

## Control Flow
`main` dispatches every dataset to `test`. The helper loops through each row, evaluates the library function, records maximum absolute and fractional differences, applies the same epsilon guard used by sibling special-function tests, and asserts the maximum relative error is below the dataset tolerance.

## Dependencies
It depends on `<limits>`, `<tr1/cmath>`, `<specfun_testcase.h>`, and the testsuite `VERIFY` machinery or debug substitute. The comments identify GNU Scientific Library as the source of the reference values.

## Integration Points
This file is the main runtime numeric check for libstdc++'s TR1 Neumann implementation. It works alongside NaN propagation tests and header compile tests to cover behavior, interface, and numerical agreement.

## Risks
The file checks only double precision numerically. Because Neumann functions have singular and oscillatory behavior, the relative-error criterion can underemphasize absolute error near sign changes, and the higher-order datasets already document enormous magnitudes and even `inf` variance in the generated metadata.

## Test/Build Signals
It is a `dg-do run` C++11 test built with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`. It runs 23 datasets, mostly of 20 samples each with one final 21-sample large-argument sweep, and tolerances range from about `5.0e-13` to `2.5e-10`.
