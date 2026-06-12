# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/03_beta/check_value.cc

## Purpose
This is the numeric reference test for `std::beta`, comparing libstdc++ results to precomputed GSL values over a grid of positive arguments.

## Important APIs/Data Structures
- `std::beta(x, y)`
- `testcase_beta<double>` from `specfun_testcase.h`
- `VERIFY`, `std::abs`, `std::numeric_limits<Ret>::epsilon()`

## Control Flow
- The file defines 10 datasets, `data001` through `data010`.
- Each dataset fixes one `x` value from `10` through `100` and sweeps 10 `y` values from `10` through `100`.
- `test(...)` computes the function result for each row, tracks max absolute and relative error, and verifies the max relative error stays below the dataset tolerance.
- `main()` runs all ten datasets in sequence.

## Dependencies
- `<cmath>`, `<limits>`
- `specfun_testcase.h`
- `testsuite_hooks.h` or debug-mode `VERIFY`
- Comments identify GSL as the reference-data source.

## Integration Points
- This test anchors numerical correctness for the beta function in the special-functions testsuite.
- It focuses on positive arguments where the library should produce finite values over a large dynamic range.

## Risks
- Coverage is limited to the encoded positive grid; reflection formulas, negative arguments, and singularities are not exercised.
- Relative-error checks skip near-zero cases.
- A few datasets allow looser tolerances (`2.5e-12` or `5e-13`) for harder magnitudes.

## Test/Build Signals
- `dg-do run`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__` is required.
- Passing means every dataset remained below its configured tolerance.
