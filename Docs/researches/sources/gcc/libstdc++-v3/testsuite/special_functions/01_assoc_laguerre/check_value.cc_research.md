# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/01_assoc_laguerre/check_value.cc

## Purpose
This is a runtime accuracy test for `std::assoc_laguerre`. It compares libstdc++'s implementation against precomputed GNU Scientific Library reference values for many `(n, m, x)` combinations and fails if the relative error exceeds per-dataset tolerances.

## Important APIs/Data Structures
- `std::assoc_laguerre(n, m, x)` from `<cmath>` is the function under test.
- `testcase_assoc_laguerre<double>` from `specfun_testcase.h` stores one expected value plus inputs.
- `VERIFY(...)` comes from `testsuite_hooks.h` unless `__TEST_DEBUG` is enabled, in which case a local debug macro prints `max_abs_frac`.
- `std::numeric_limits<Ret>::epsilon()` and `std::abs` are used to gate relative-error checks.

## Control Flow
- The file defines 64 constant datasets, `data001` through `data064`.
- Each dataset contains 11 sample points and a matching tolerance constant.
- The parameter sweep covers `n` values `0, 1, 2, 5, 10, 20, 50, 100`, `m` values `0, 1, 2, 5, 10, 20, 50, 100`, and `x` values from `0` to `100` in steps of `10`.
- `test(...)` iterates over one dataset, calls `std::assoc_laguerre`, computes absolute and relative error, and tracks the maximum relative error only when both actual and expected magnitudes exceed `10 * epsilon`.
- `main()` calls `test(...)` once for every dataset and returns `0`.

## Dependencies
- `<cmath>` for the special function and `std::abs`.
- `<limits>` for machine epsilon.
- `specfun_testcase.h` for testcase layout.
- `testsuite_hooks.h` for the DejaGNU `VERIFY` assertion hook.
- The file comments state the numeric baselines were generated from GSL; that dependency is informational only, not a build-time include.

## Integration Points
- DejaGNU directives mark this as a C++11 runtime test and define `__STDCPP_WANT_MATH_SPEC_FUNCS__`, which enables the special-function overloads in libstdc++.
- The test is part of the `special_functions/01_assoc_laguerre` testsuite slice and exercises the `<cmath>` front door rather than internal implementation symbols.
- Because it uses `VERIFY`, failures integrate with the testsuite harness rather than custom output parsing.

## Risks
- Coverage is broad but table-driven; it only checks points already encoded in the file.
- The acceptance metric is relative error only for non-near-zero results, so behavior around zeros is less stressed.
- Large-order cases relax tolerances up to `5e-12` and `2.5e-12`, so small regressions in numerically difficult regions can still pass.
- The report can only infer testcase field layout from usage because `specfun_testcase.h` was not inspected per the work-item boundary.

## Test/Build Signals
- `// { dg-do run { target c++11 } }` means the test must compile and execute.
- `// { dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__" }` is required for API visibility.
- Successful execution means every dataset stayed below its tolerance; any failure trips `VERIFY`.
