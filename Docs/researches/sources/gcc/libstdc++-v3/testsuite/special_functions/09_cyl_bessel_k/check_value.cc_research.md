# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/09_cyl_bessel_k/check_value.cc

## Purpose
This is the numeric regression test for `std::cyl_bessel_k`. It compares the implementation against embedded reference tables over low and high `x` ranges, spanning small fractional orders through very large orders where the function values become extremely large or extremely small.

## Important APIs and Data Structures
- `std::cyl_bessel_k(nu, x)` is the function under test.
- `testcase_cyl_bessel_k<double>` from `specfun_testcase.h` stores the reference value and inputs.
- Dataset arrays `data007` through `data028` contain 20 samples each, with matching tolerance constants.
- `VERIFY` is used on the maximum relative error gathered by the templated `test(...)` helper.

## Control Flow
`main()` invokes `test(...)` for each dataset. The helper iterates through the table, computes the function value, accumulates maximum absolute and relative error, suppresses relative-error calculation near zero using `10 * epsilon`, and finally asserts that the worst fractional error stays below the dataset tolerance.

## Dependencies
- `<limits>` and `<cmath>`.
- `specfun_testcase.h` and `testsuite_hooks.h`.
- C++11 runtime with `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This is part of the libstdc++ special-functions accuracy suite. It is the primary regression signal for the Bessel K implementation and depends on the fidelity of the generated in-source tables.

## Risks
- Some datasets cover huge magnitudes and comment blocks already show `variance` and `stddev` overflowing to `inf`; that hints at numerically stressful regions where tolerance interpretation is fragile.
- The test reports only relative-error thresholding, which is less informative for tiny reference values.
- Reference provenance is manual and external to the build, so keeping tables synchronized with intended oracles takes extra discipline.

## Test/Build Signals
- `dg-do run` plus `__STDCPP_WANT_MATH_SPEC_FUNCS__` makes this a runtime API-and-accuracy gate.
- The file banner states the tables were generated against GSL.
- Tolerances tighten or relax by dataset, with the loosest tables corresponding to the hardest large-order regimes.

