# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/04_comp_ellint_1/check_value.cc

## Purpose
This file validates `std::comp_ellint_1` numerically against a fixed Boost-derived reference table.

## Important APIs/Data Structures
- `std::comp_ellint_1(k)`
- `testcase_comp_ellint_1<double>`
- `VERIFY`, `std::abs`, `std::numeric_limits<Ret>::epsilon()`

## Control Flow
- One dataset, `data001`, stores 19 expected values.
- The input sweep covers `k` from `-0.9` to `0.9` in `0.1` increments.
- `test(...)` evaluates each point, tracks maximum relative error when values are not near zero, and verifies it is below `2.5e-13`.
- `main()` runs the single dataset.

## Dependencies
- `<cmath>`, `<limits>`
- `specfun_testcase.h`
- `testsuite_hooks.h`
- Comments cite Boost as the reference-value source.

## Integration Points
- This is the main runtime accuracy check for the first complete elliptic integral in this subset.
- It exercises only the public `<cmath>` interface.

## Risks
- Coverage is a narrow parameter line, not a large 2D grid.
- The singular endpoint behavior at `|k| = 1` is not directly covered.

## Test/Build Signals
- `dg-do run`
- Special-functions macro enabled
- Pass condition is `max_abs_frac < toler001`
