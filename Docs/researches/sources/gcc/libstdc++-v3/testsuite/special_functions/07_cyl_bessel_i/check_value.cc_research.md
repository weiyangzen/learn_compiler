# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/07_cyl_bessel_i/check_value.cc

## Purpose
This is the main runtime accuracy test for `std::cyl_bessel_i`, using GSL-derived reference tables over a wide range of orders and arguments.

## Important APIs/Data Structures
- `std::cyl_bessel_i(nu, x)`
- `testcase_cyl_bessel_i<double>`
- `VERIFY`, `std::abs`, `std::numeric_limits<Ret>::epsilon()`

## Control Flow
- The file defines datasets `data007` through `data026`; there are 20 datasets total.
- The first block, `data007` through `data015`, sweeps orders `nu = 0, 1/3, 1/2, 2/3, 1, 2, 5, 10, 20` with `x` from `0` to `5` in `0.25` steps.
- The second block, `data016` through `data026`, sweeps orders `nu = 0, 1/3, 1/2, 2/3, 1, 2, 5, 10, 20, 50, 100` with `x` from `0` to `100` in steps of `5`.
- `test(...)` computes each row, tracks max absolute and relative error, and verifies the maximum relative error remains under the per-dataset tolerance.
- `main()` runs all 20 datasets; the numbering starts at `data007`, so the missing lower numbers are historical/organizational rather than a runtime branch.

## Dependencies
- `<cmath>`, `<limits>`
- `specfun_testcase.h`
- `testsuite_hooks.h`
- Reference values are documented as GSL-generated.

## Integration Points
- This is the broadest numeric test in the requested subset and stresses both moderate and very large magnitudes.
- It pairs with `pr56216.cc` for the `x == 0` regression and with `check_nan.cc` for propagation semantics.

## Risks
- Very large-value datasets have enormous absolute differences but still small relative errors; this makes the tolerance logic sensitive to scaling assumptions.
- Near-zero outputs bypass relative-error checks.
- The file uses relaxed tolerances up to `2.5e-11` for the hardest high-order dataset.

## Test/Build Signals
- `dg-do run`
- Special-functions macro enabled
- Pass condition is per-dataset relative error staying below configured tolerances from `1e-12` to `2.5e-11`.
