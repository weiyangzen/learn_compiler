# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/20_riemann_zeta/check_value_neg.cc

## Purpose
Runtime numerical regression for Riemann zeta TR1 special-function entry points against static reference tables derived from GNU Scientific Library. It checks that the libstdc++ implementation stays within the recorded tolerance envelope for representative orders, degrees, or arguments.

## Important APIs/Data Structures
The main structures are `check_value_neg` data tables declared as `dataNNN[]`, paired `tolerNNN` constants (2 datasets and 2 declared tolerances), the templated comparison helper, and `std::tr1::riemann_zeta`. The helper computes `max_abs_diff` and `max_abs_frac` over each dataset before applying `VERIFY(max_abs_frac < toler)`.

## Control Flow
main() invokes the shared comparison helper once per dataset (`data001` through the last declared table). For each dataset, the helper loops over every row, evaluates `std::tr1::riemann_zeta` using the stored parameters, tracks worst-case absolute and fractional error, and then verifies that the largest fractional deviation stays below the dataset-specific tolerance.

## Dependencies
Dependencies are `<limits>`, `<tr1/cmath>`, `<specfun_testcase.h>`. Simulator builds can reduce work through `MAX_ITERATIONS` where present, and the run mode is enabled through the TR1 special-function macro in DejaGnu options.

## Integration Points
This file is the executable conformance anchor for `20_riemann_zeta` and complements the compile smoke tests plus the NaN test in the same directory. It is wired into the libstdc++ testsuite through `VERIFY`, DejaGnu run directives, and the TR1 special-function enable macro when required.

## Risks
These tests are intentionally floating-point sensitive. Large-order spherical functions and zeta near singular regions can magnify platform differences, so the tolerance constants are the real portability contract. The tests also mostly exercise the `double` path encoded by the static fixtures, leaving broader type coverage to sibling compile and NaN tests.

## Test/Build Signals
DejaGnu directives are `dg-do run { target c++11 ; dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__" ; dg-additional-options "-DMAX_ITERATIONS=5" { target simulator `. Expected signals are a successful `dg-do run`, stable floating-point results within the declared tolerances, and in some zeta cases bounded iteration counts on simulator targets.
