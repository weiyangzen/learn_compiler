# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/20_sph_legendre/check_value.cc

## Purpose
Runs a numeric regression suite for `std::sph_legendre` by comparing many `(l, m, theta)` cases against precomputed GNU Scientific Library reference values.

## Important APIs/Data Structures
`testcase_sph_legendre<double>` stores expected outputs, `std::sph_legendre` computes the library result, `VERIFY` enforces the tolerance check, and the templated `test` helper computes `max_abs_diff` and `max_abs_frac` across each dataset.

## Control Flow
The file declares 36 static data tables with matching tolerance constants, the `test` template loops over one table, skips fractional-error accounting for near-zero values using machine epsilon, and `main` invokes `test` for every dataset in order.

## Dependencies
It depends on `<limits>`, `<cmath>`, `specfun_testcase.h`, and either `testsuite_hooks.h` or an `__TEST_DEBUG` stream-based `VERIFY` definition.

## Integration Points
This is a libstdc++ testsuite runtime case gated by `dg-do run` and `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, so it validates the C++ special-functions interface rather than any project-local wrapper.

## Risks
The oracle data is large and hand-generated, so stale regeneration is a maintenance risk; the test only asserts fractional error for non-tiny values, which can hide absolute-error regressions close to zero.

## Test/Build Signals
Build signals are the `c++11` run directive and the math-spec-functions macro; success requires all dataset calls in `main` to keep `max_abs_frac < tolerNNN`.
