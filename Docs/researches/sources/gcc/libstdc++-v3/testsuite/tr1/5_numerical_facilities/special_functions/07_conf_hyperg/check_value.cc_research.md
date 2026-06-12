# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/07_conf_hyperg/check_value.cc

## Purpose
This is the main numeric-accuracy test for `std::tr1::conf_hyperg`, using a large fixed reference matrix to validate the TR1 confluent hypergeometric implementation.

## Important APIs/Data Structures
- `std::tr1::conf_hyperg(a, c, x)` is the function under test.
- `testcase_conf_hyperg<double>` from `specfun_testcase.h` stores expected value `f0` and the three parameters `a`, `c`, and `x`.
- The file defines 70 datasets (`data001` through `data070`), each paired with a tolerance constant.
- `VERIFY`, `std::numeric_limits<Ret>::epsilon()`, and `std::abs` provide the shared comparison harness.

## Control Flow
- The dataset grid spans `a` values `{0, 0.5, 1, 2, 5, 10, 20}` and `c` values `1` through `10`.
- Each dataset contains 21 sample points with `x` running from `-10` to `10` in unit steps, for 1470 total reference evaluations.
- The templated `test` loop computes `conf_hyperg`, tracks worst absolute and relative error, and verifies the worst relative error is below the dataset-specific tolerance.
- `main` invokes `test` sequentially on all 70 datasets.

## Dependencies
- `<limits>`
- `<tr1/cmath>`
- `<testsuite_hooks.h>` or the local debug `VERIFY`
- `<specfun_testcase.h>`

## Integration Points
- DejaGnu runs this under C++11 with `__STDCPP_WANT_MATH_SPEC_FUNCS__`, so it directly validates libstdc++'s opt-in TR1 special-function implementation.
- The broad parameter grid makes this file the primary integration signal for `conf_hyperg` correctness in the listed subset.

## Risks
- All reference tables are for `double`, so overload-specific precision issues in `float` or `long double` are not addressed here.
- Tolerances are mostly `2.5e-13`, but several harder regions relax substantially, especially for larger `a` and some low-to-mid `c` bands, reaching as high as `1e-6`; that signals numerically sensitive areas where regressions may only be caught coarsely.
- The grid is broad but still regular, so pathologies outside `x in [-10, 10]` or for non-tabulated `a/c` combinations are not covered.

## Test/Build Signals
- `// { dg-do run { target c++11 } }` requires compile and execution.
- `// { dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__" }` is necessary for the TR1 special-function declarations.
- Dataset-specific tolerances encode expected difficulty; spikes in those tolerances are an important signal about unstable numerical regions.
