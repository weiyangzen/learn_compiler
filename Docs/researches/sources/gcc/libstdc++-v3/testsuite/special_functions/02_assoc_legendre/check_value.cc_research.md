# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/02_assoc_legendre/check_value.cc

## Purpose
This file performs runtime accuracy testing for `std::assoc_legendre` against precomputed GSL reference data across a wide range of degrees, orders, and `x` values.

## Important APIs/Data Structures
- `std::assoc_legendre(l, m, x)`
- `testcase_assoc_legendre<double>` from `specfun_testcase.h`
- `VERIFY`, `std::abs`, and `std::numeric_limits<Ret>::epsilon()`

## Control Flow
- The file defines 36 datasets, `data001` through `data036`, each with 21 samples and its own tolerance.
- The sweep covers `l` values `0, 1, 2, 5, 10, 20, 50, 100`, `m` values up to the same scale, and `x` from `-1.0` to `1.0` in `0.1` increments.
- `test(...)` walks one dataset, computes the function result, tracks max absolute and relative error, and asserts the maximum relative error stays below the dataset tolerance.
- `main()` invokes `test(...)` for every dataset.

## Dependencies
- `<cmath>` and `<limits>`
- `specfun_testcase.h`
- `testsuite_hooks.h` or the local debug `VERIFY` definition
- The file comment records GSL as the origin of the reference values.

## Integration Points
- The test is compiled with `-ffp-contract=off`, which suggests sensitivity to fused operations and rounding differences.
- It is the primary numeric validation for the `02_assoc_legendre` directory and complements compile, NaN, and regression tests.

## Risks
- Tolerance rises to `2.5e-12` for high-order/high-degree cases, so small regressions in difficult regions might remain below threshold.
- Relative error is skipped when expected or actual output is near zero.
- The report can only infer testcase structure from call sites because helper headers were intentionally not researched.

## Test/Build Signals
- `dg-do run` marks it as an executable test.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__` must be defined.
- `-ffp-contract=off` is part of the test contract and likely intended to stabilize floating-point comparison results.
