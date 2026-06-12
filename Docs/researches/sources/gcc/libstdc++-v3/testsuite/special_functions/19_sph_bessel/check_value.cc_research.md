# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/19_sph_bessel/check_value.cc

## Purpose
This file performs table-driven numeric validation for `std::sph_bessel` against GSL-generated reference data. It contains 14 datasets of 21 points each, covering multiple orders with progressively relaxed tolerances for more difficult cases.

## Important APIs/Data Structures
- `testcase_sph_bessel<double>` arrays `data001` through `data014`
- `std::sph_bessel`
- Tolerances ranging from `2.5e-13` up to `2.5e-10`, with several intermediate `1e-12` to `1e-11` level relaxations
- `max_abs_diff`, `max_abs_frac`
- `VERIFY`

## Control Flow
The templated `test` helper iterates a dataset, computes `std::sph_bessel(data[i].n, data[i].x)`, compares with the stored reference `f0`, tracks worst-case absolute and fractional error, and verifies the fractional maximum stays below the dataset tolerance. `main()` invokes the helper across all 14 datasets.

## Dependencies
- `<limits>`, `<cmath>`
- `<specfun_testcase.h>`
- `<testsuite_hooks.h>` or debug `iostream`
- `dg-do run { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This is the main semantic test for spherical Bessel evaluation in the libstdc++ suite. The varied tolerances reflect that some order/argument regions are numerically harder and likely stress recurrence stability.

## Risks
- The need for much looser tolerances in later datasets suggests the implementation may be sensitive for higher orders or harder regions.
- Only `std::sph_bessel` is evaluated at runtime; the `f` and `l` named wrappers are only checked elsewhere.
- 21-point datasets can miss oscillatory local failures between samples.

## Test/Build Signals
- Expected action: all 14 dataset checks pass within their individual tolerances.
- Failure indicates numeric regression, often in recurrence stability, scaling, or special-case handling for selected orders.
