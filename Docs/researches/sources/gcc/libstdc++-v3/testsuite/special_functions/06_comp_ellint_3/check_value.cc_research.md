# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/06_comp_ellint_3/check_value.cc

## Purpose
This file validates `std::comp_ellint_3` numerically against precomputed reference values across a grid of modulus `k` and characteristic `nu`.

## Important APIs/Data Structures
- `std::comp_ellint_3(k, nu)`
- `testcase_comp_ellint_3<double>`
- `VERIFY`, `std::abs`, `std::numeric_limits<Ret>::epsilon()`

## Control Flow
- Nineteen datasets, `data001` through `data019`, are defined.
- Each dataset fixes one `k` value from `-0.9` to `0.9` and sweeps 10 `nu` values from `0.0` to `0.9`.
- `test(...)` evaluates each row, tracks max absolute and relative error, and asserts the max relative error stays below `2.5e-13`.
- `main()` runs every dataset sequentially.

## Dependencies
- `<cmath>`, `<limits>`
- `specfun_testcase.h`
- `testsuite_hooks.h`
- Comments mention both GSL and Boost in the file history; the per-table comments here identify Boost-derived comparisons.

## Integration Points
- This is the main runtime accuracy coverage for `comp_ellint_3`.
- It complements `check_nan.cc` for propagation semantics and `pr66689.cc` for a historical bug.

## Risks
- The test covers a rectangular table but not singularities or values outside the encoded `nu` range.
- Relative error near zero is intentionally skipped.

## Test/Build Signals
- `dg-do run`
- Feature macro enabled
- Success means every dataset meets its tolerance.
