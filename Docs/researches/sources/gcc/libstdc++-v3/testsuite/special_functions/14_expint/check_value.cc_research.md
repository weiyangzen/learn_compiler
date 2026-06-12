# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/14_expint/check_value.cc

## Purpose
This is the main numeric-accuracy test for `std::expint`. It compares libstdc++ results against GNU Scientific Library reference data across two 50-point datasets covering large negative and positive inputs.

## Important APIs/Data Structures
- `testcase_expint<double>` arrays `data001[50]` and `data002[50]` from `<specfun_testcase.h>`
- `std::expint`
- `VERIFY`
- Tolerances `toler001` and `toler002`, both `2.5e-13`
- Internal metrics `max_abs_diff` and `max_abs_frac`

## Control Flow
The templated `test` function iterates each dataset, evaluates `std::expint(data[i].x)`, compares against `f0`, tracks maximum absolute and fractional error, and verifies the maximum fractional error stays below the provided tolerance. `main()` runs `test` for both datasets.

## Dependencies
- `<limits>`, `<cmath>`
- `<specfun_testcase.h>`
- `<testsuite_hooks.h>` unless `__TEST_DEBUG` is defined, in which case the file uses `iostream` and a debug `VERIFY`
- `dg-do run { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
The file is part of the standard libstdc++ table-driven validation pattern for special functions. The reference comments state the values were generated with GSL, tying this test to the shared `specfun_testcase` support types used across neighboring directories.

## Risks
- Positive inputs produce extremely large magnitudes, so the test relies on relative error and could still miss overflow-path issues outside the sampled range.
- Only the generic `std::expint` template path is measured at runtime; named `f`/`l` wrappers are checked elsewhere only for compilation and NaN behavior.
- The test assumes the GSL-generated tables are authoritative.

## Test/Build Signals
- Expected action: run successfully with maximum fractional error below `2.5e-13` for both datasets.
- A failure highlights numeric drift versus the reference tables, not just API exposure issues.
