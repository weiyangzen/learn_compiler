# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/17_legendre/check_value.cc

## Purpose
This table-driven runtime test validates `std::legendre` numerically against GSL-generated reference values. It uses eight 21-point datasets for orders `l = 0, 1, 2, 5, 10, 20, 50, 100`.

## Important APIs/Data Structures
- `testcase_legendre<double>` arrays `data001` through `data008`
- `std::legendre`
- Tolerances `toler001` through `toler008`; most are `2.5e-13`, with `toler008 = 5.0e-13`
- Error trackers `max_abs_diff`, `max_abs_frac`
- `VERIFY`

## Control Flow
The templated `test` helper iterates a dataset, computes `std::legendre(data[i].l, data[i].x)`, compares against the expected `f0`, records worst-case absolute and fractional error, and verifies the fractional error remains under tolerance. `main()` executes the helper across all eight datasets.

## Dependencies
- `<limits>`, `<cmath>`
- `<specfun_testcase.h>`
- `<testsuite_hooks.h>` or debug `iostream`
- `dg-do run { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This is the directory's main correctness harness. It reuses the libstdc++ special-functions testing pattern and validates the public `std::legendre` wrapper against precomputed external data.

## Risks
- Only sampled points are validated, so root neighborhoods and endpoint behavior may still be underexplored.
- The runtime path exercises the generic template only; `legendref` and `legendrel` are covered separately by compile and NaN tests.
- Larger orders get only 21 samples each, which may miss oscillation-sensitive defects.

## Test/Build Signals
- Expected action: runtime success with all datasets below tolerance.
- Failure indicates a numerical regression in the Legendre implementation or its wrapper.
