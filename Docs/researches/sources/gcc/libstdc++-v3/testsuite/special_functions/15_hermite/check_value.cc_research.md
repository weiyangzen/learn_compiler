# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/15_hermite/check_value.cc

## Purpose
This is the main accuracy regression for `std::hermite`. It compares libstdc++ output against GSL-derived reference tables spanning 15 datasets: eight dense 201-point sweeps for orders `n = 0, 1, 2, 5, 10, 20, 50, 100`, six 9-point spot checks for `n = 8, 18, 32, 50, 72, 128`, and one 7-point high-order check for `n = 200`.

## Important APIs/Data Structures
- `testcase_hermite<double>` arrays `data001` through `data015`
- `std::hermite`
- Per-dataset tolerances `toler001` through `toler015`, all set to `2.5e-13`
- Shared error accumulators `max_abs_diff` and `max_abs_frac`
- `VERIFY` with an optional debug-mode replacement

## Control Flow
The templated `test` helper loops over each dataset, evaluates `std::hermite(data[i].n, data[i].x)`, compares with `f0`, tracks the maximum absolute and fractional discrepancies, and verifies the maximum fractional error is below the dataset tolerance. `main()` invokes `test` for all 15 datasets.

## Dependencies
- `<limits>`, `<cmath>`
- `<specfun_testcase.h>`
- `<testsuite_hooks.h>` or `iostream` in `__TEST_DEBUG` mode
- `dg-do run { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file follows the standard special-functions table-driven harness used across libstdc++. It is the directory's primary semantic validation and relies on the shared `testcase_hermite` support type from `specfun_testcase.h`.

## Risks
- High-order Hermite values grow quickly, so cancellation and overflow edge cases may still be underrepresented outside the sampled grid.
- The runtime path exercises only `std::hermite`; type-specific wrappers are validated elsewhere only for presence and NaN handling.
- Because all tolerances are uniform, the test may be stricter than necessary for some very large orders and looser than ideal for trivial orders.

## Test/Build Signals
- Expected action: run successfully with each dataset staying under `2.5e-13` maximum fractional error.
- Failure indicates numerical deviation from the reference tables, likely in recurrence or scaling logic.
