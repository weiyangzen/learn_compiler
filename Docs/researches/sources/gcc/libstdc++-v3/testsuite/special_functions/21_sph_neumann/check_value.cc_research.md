# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/21_sph_neumann/check_value.cc

## Purpose
Compares `std::sph_neumann` against precomputed reference values over many orders and argument ranges, including numerically extreme regimes.

## Important APIs/Data Structures
`testcase_sph_neumann<double>` holds the reference tables, `std::sph_neumann` computes the result under test, and the templated `test` helper tracks `max_abs_diff` and `max_abs_frac` before `VERIFY`ing the tolerance.

## Control Flow
The file defines 16 datasets with separate tolerances, the `test` loop evaluates one dataset while suppressing fractional-error accounting for near-zero values, and `main` runs the helper over every table sequentially.

## Dependencies
It pulls in `<limits>`, `<cmath>`, `specfun_testcase.h`, and `testsuite_hooks.h` or a debug `VERIFY` replacement.

## Integration Points
Like the Legendre value test, this is a standalone libstdc++ runtime oracle case enabled by `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Risks
Several tables intentionally exercise gigantic magnitudes, so the test is sensitive to backend accuracy changes; because the final assertion only uses `max_abs_frac`, absolute-error-only drift near zeros can evade detection.

## Test/Build Signals
The `c++11` runtime directive and the tolerance gates in `main` are the test/build signals; every dataset must finish with `max_abs_frac < tolerNNN`.
