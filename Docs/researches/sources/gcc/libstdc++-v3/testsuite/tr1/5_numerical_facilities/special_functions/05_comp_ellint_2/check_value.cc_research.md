# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/05_comp_ellint_2/check_value.cc

## Purpose
This file is the numeric-accuracy test for `std::tr1::comp_ellint_2`, comparing computed values against a fixed reference table for representative `k` inputs.

## Important APIs/Data Structures
- `std::tr1::comp_ellint_2(k)` is the function under test.
- `testcase_comp_ellint_2<double>` from `specfun_testcase.h` stores expected output `f0` and parameter `k`.
- `VERIFY`, `std::numeric_limits<Ret>::epsilon()`, and `std::abs` support tolerance checking.

## Control Flow
- `data001` contains 19 double-precision samples for `k` values from `-0.9` to `0.9`.
- The templated `test` loop computes each function result, tracks maximum absolute and relative error, and ignores relative error when the magnitudes are too close to machine epsilon.
- `main` executes the dataset with a tolerance of `2.5e-13`.

## Dependencies
- `<limits>`
- `<tr1/cmath>`
- `<testsuite_hooks.h>` or the local debug `VERIFY`
- `<specfun_testcase.h>`

## Integration Points
- The file participates in the libstdc++ testsuite's TR1 special-function validation path.
- DejaGnu enables `__STDCPP_WANT_MATH_SPEC_FUNCS__`, so this test is tied to the opt-in special-function surface.

## Risks
- Coverage is again limited to `double` and one one-dimensional parameter sweep.
- The table is static, so drift in external reference generation would require manual regeneration.
- The relative-error metric can hide meaningful issues near zero where the branch skips fractional comparison.

## Test/Build Signals
- `dg-do run` under C++11 indicates compile plus execution is required.
- The tolerance is explicit and tight, making this a precision-sensitive regression test rather than a broad smoke test.
