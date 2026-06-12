# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/05_comp_ellint_2/check_value.cc

## Purpose
This file numerically validates `std::comp_ellint_2` against a Boost-derived reference table.

## Important APIs/Data Structures
- `std::comp_ellint_2(k)`
- `testcase_comp_ellint_2<double>`
- `VERIFY`, `std::abs`, `std::numeric_limits<Ret>::epsilon()`

## Control Flow
- One dataset with 19 rows covers `k` from `-0.9` to `0.9`.
- `test(...)` computes each result, tracks max absolute and relative error, and verifies the maximum relative error is below `2.5e-13`.
- `main()` runs the single dataset.

## Dependencies
- `<cmath>`, `<limits>`
- `specfun_testcase.h`
- `testsuite_hooks.h`
- Comments say the baseline came from Boost.

## Integration Points
- This is the main accuracy gate for `comp_ellint_2` within the selected source subset.

## Risks
- Endpoint behavior at `|k| = 1` is not tested.
- The grid is one-dimensional and relatively small.

## Test/Build Signals
- `dg-do run`
- Special-functions macro enabled
- Pass condition is the single `VERIFY(max_abs_frac < toler001)`
