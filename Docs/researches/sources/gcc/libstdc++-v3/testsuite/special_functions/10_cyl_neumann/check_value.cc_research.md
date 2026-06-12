# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/10_cyl_neumann/check_value.cc

## Purpose
This file is the main accuracy test for `std::cyl_neumann`. It validates values across fractional and integral orders, small and large arguments, and an extra long-range sweep for order 100 where oscillatory behavior is more pronounced.

## Important APIs and Data Structures
- `std::cyl_neumann(nu, x)` is the target API.
- `testcase_cyl_neumann<double>` from `specfun_testcase.h`.
- Dataset arrays `data007` through `data029`, mostly 20 points each, with `data029` extending the large-argument sweep to 21 points.
- Per-dataset tolerances capture expected difficulty differences between regions.

## Control Flow
The file follows the same table-driven harness pattern as the other special-function value tests. `main()` dispatches all datasets into a templated `test(...)` helper, which evaluates the function, accumulates maximum absolute and relative error, skips relative error near zero, and asserts the tolerance bound with `VERIFY`.

## Dependencies
- `<limits>`, `<cmath>`, `testsuite_hooks.h`, and `specfun_testcase.h`.
- C++11 runtime mode with `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This is a direct regression gate for libstdc++'s Neumann implementation. It also acts as a stress test for numerically hard high-order regions that share implementation infrastructure with the other Bessel-family functions.

## Risks
- Several high-order datasets show enormous magnitudes and `inf` variance in the comments, which suggests the oracle-generation and comparison regime is operating near numeric limits.
- Tolerances widen substantially for some large-argument or large-order tables, so small degradations can be masked.
- The test ignores mixed-type calls and only probes the double-based table path.

## Test/Build Signals
- The banner identifies GSL as the source of comparison values.
- `dg-do run` and the feature macro make this a runtime numerical conformance test.
- The extra `data029` block is a useful signal that order-100 asymptotic behavior needed dedicated coverage beyond the default grids.

