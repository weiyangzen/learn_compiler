# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/20_riemann_zeta/check_value_pos.cc

## Purpose
Runtime numerical regression for positive zeta inputs using one dense static dataset and a dedicated `test001<Tp>()` loop. It is narrower than the other generated special-function checks because it carries a hand-written local fixture style instead of the shared `<specfun_testcase.h>` template scaffolding.

## Important APIs/Data Structures
The central pieces are `testcase_riemann_zeta<double> data001[]`, `test001<Tp>()`, the `MAX_ITERATIONS` throttle for simulator targets, and `std::tr1::riemann_zeta`. The helper tracks `max_abs_diff` and `max_abs_frac`, then requires the fractional error to stay below a hard-coded `2.5000000000000020e-13` threshold.

## Control Flow
main() calls `test001<double>()`. The helper iterates from `0` to `MAX_ITERATIONS - 1`, evaluates the function on each stored `x`, tracks the largest absolute and fractional deviation, and finishes with one `VERIFY` on the worst observed fraction.

## Dependencies
Dependencies are `<tr1/cmath>`, `<iostream>`, `<testsuite_hooks.h>`, `"../testcase.h"`. Unlike the sibling negative-input test, this file uses the local `../testcase.h` struct definition rather than `<specfun_testcase.h>`.

## Integration Points
This file is the executable conformance anchor for `20_riemann_zeta` and complements the compile smoke tests plus the NaN test in the same directory. It is wired into the libstdc++ testsuite through `VERIFY`, DejaGnu run directives, and the TR1 special-function enable macro when required.

## Risks
These tests are intentionally floating-point sensitive. Large-order spherical functions and zeta near singular regions can magnify platform differences, so the tolerance constants are the real portability contract. The tests also mostly exercise the `double` path encoded by the static fixtures, leaving broader type coverage to sibling compile and NaN tests.

## Test/Build Signals
DejaGnu directives are `dg-options "-DMAX_ITERATIONS=5" { target simulator `. Expected signals are a successful `dg-do run`, stable floating-point results within the declared tolerances, and in some zeta cases bounded iteration counts on simulator targets.
