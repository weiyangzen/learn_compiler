# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/16_laguerre/check_value.cc

## Purpose
This file validates the numeric accuracy of `std::laguerre` against GSL-generated reference tables. It contains eight 21-point datasets for degrees `n = 0, 1, 2, 5, 10, 20, 50, 100`.

## Important APIs/Data Structures
- `testcase_laguerre<double>` arrays `data001` through `data008`
- `std::laguerre`
- Tolerances `toler001` to `toler008`; most are `2.5e-13`, while `toler005` and `toler006` are `5.0e-13`
- `max_abs_diff`, `max_abs_frac`
- `VERIFY`

## Control Flow
The templated `test` function iterates the supplied dataset, computes `std::laguerre(data[i].n, data[i].x)`, compares to the reference `f0`, updates worst-case absolute and fractional error, and verifies the fractional error is below tolerance. `main()` runs the helper for all eight datasets.

## Dependencies
- `<limits>`, `<cmath>`
- `<specfun_testcase.h>`
- `<testsuite_hooks.h>` or debug `iostream` mode
- `dg-do run { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This is the directory's core semantic test and uses the same libstdc++ shared testcase pattern as other special-function suites. It ties the public `std::laguerre` entry point to precomputed external reference values.

## Risks
- Coverage is broad across degrees but sparse per degree compared with the Hermite suite.
- The test only measures the generic `std::laguerre` runtime path.
- Tolerance relaxations for two datasets imply those degrees are more numerically sensitive and may still hide smaller regressions.

## Test/Build Signals
- Expected action: run successfully with each dataset under its configured tolerance.
- Failure points to numerical instability or a regression in the recurrence/evaluation implementation.
