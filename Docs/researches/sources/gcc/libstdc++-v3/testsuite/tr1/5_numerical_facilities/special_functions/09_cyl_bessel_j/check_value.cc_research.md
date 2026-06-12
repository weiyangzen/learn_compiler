# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/09_cyl_bessel_j/check_value.cc

## Purpose
This is the runtime accuracy sweep for `std::tr1::cyl_bessel_j`. It validates the implementation against precomputed reference values over ordinary ranges, high orders, and one large-argument oscillatory regime.

## Important APIs/Data Structures
The main API is `std::tr1::cyl_bessel_j(nu, x)`. Expected values are encoded in `testcase_cyl_bessel_j<double>` arrays `data007` through `data027`, each paired with a `tolerNNN`, and checked by a reusable templated `test` helper.

## Control Flow
`main` invokes `test` on every dataset. `test` loops through the records, computes the current library result, updates `max_abs_diff` and `max_abs_frac`, ignores fractional comparisons near zero using a `10 * epsilon` gate, and finishes by asserting the maximum relative error stays below the dataset tolerance.

## Dependencies
The file depends on `<limits>`, `<tr1/cmath>`, `<specfun_testcase.h>`, and `testsuite_hooks.h` unless `__TEST_DEBUG` switches it to an iostream-based local verifier. The header comments cite GNU Scientific Library reference values.

## Integration Points
This is the main numeric-validation piece for the TR1 Bessel-J implementation exposed by libstdc++. It complements `check_nan.cc`, the compile-only header checks, and the zero-argument regression elsewhere in the same special-function cluster.

## Risks
Only the double overload is numerically validated even though the test helper is templated. Relative-error gating can under-report issues near roots of the oscillatory function, and the last dataset's `nu = 100`, `x = 1000..3000` sweep shows the file is intentionally probing a regime where cancellation and phase drift are plausible failure modes.

## Test/Build Signals
The file is marked `dg-do run { target c++11 }` and compiled with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`. It runs 21 datasets of 21 samples each, with tolerances spanning roughly `2.5e-13` to `2.5e-10`.
