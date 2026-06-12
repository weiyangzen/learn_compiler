# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/13_ellint_2/check_value.cc

## Purpose
This is the runtime accuracy test for `std::tr1::ellint_2`, the incomplete elliptic integral of the second kind. It compares libstdc++ results against precomputed reference tables over the same symmetric modulus/amplitude grid used by the first-kind test.

## Important APIs/Data Structures
The file exercises `std::tr1::ellint_2(k, phi)`. Reference values are stored in `testcase_ellint_2<double>` arrays `data001` through `data019`, each with 10 samples and a `tolerNNN`, with validation performed by a templated `test` helper.

## Control Flow
`main` calls `test` for every dataset. The helper computes the current function value for each row, tracks the largest absolute and relative differences, excludes near-zero cases from the relative-error path via an epsilon guard, and finishes with `VERIFY(max_abs_frac < toler)`.

## Dependencies
It relies on `<limits>`, `<tr1/cmath>`, `<specfun_testcase.h>`, and the testsuite verifier machinery or the local debug replacement. The generated comments identify Boost-derived reference values through the `f_Boost` label.

## Integration Points
This file is the primary numeric regression guard for the TR1 second-kind elliptic integral implementation. It pairs with NaN handling and compile-only checks to cover the public API from several angles.

## Risks
The numeric comparison is double-only despite the templated harness. The tested domain is limited to `phi` between `0` and `pi/2` and `k` between roughly `-0.9` and `0.9`, so more singular or continuation-heavy regions are not exercised here.

## Test/Build Signals
DejaGnu runs the file under C++11 with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`. It executes 19 datasets of 10 samples each, and all tolerances are `2.5e-13`.
