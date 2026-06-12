# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/12_ellint_2/check_value.cc

## Purpose
This file numerically validates `std::ellint_2` across the same modulus and amplitude grid used for the first-kind elliptic integral tests. It is the main accuracy regression test for the incomplete elliptic integral of the second kind.

## Important APIs and Data Structures
- `std::ellint_2(k, phi)` is the target function.
- `testcase_ellint_2<double>` from `specfun_testcase.h`.
- Dataset arrays `data001` through `data019`, each with 10 samples and a paired tolerance.
- The shared `VERIFY`-based comparison harness computes max relative error.

## Control Flow
`main()` calls the templated `test(...)` helper for all 19 datasets. The helper evaluates the function on every row, tracks absolute and relative error, suppresses near-zero relative comparisons, and asserts the worst-case fractional error against the dataset tolerance.

## Dependencies
- `<limits>`, `<cmath>`, `testsuite_hooks.h`, and `specfun_testcase.h`.
- C++11 runtime mode with `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This is the key numerical regression file for libstdc++'s `ellint_2` implementation. It integrates with the same special-function harness pattern used across the testsuite.

## Risks
- As with `ellint_1/check_value.cc`, the file banner names GSL while the inline error comments refer to `f_Boost`; that split provenance is easy to forget and hard to audit later.
- The sampled domain is moderate and structured, so singular or extreme-value behavior is only partially represented.
- The file computes `max_abs_diff` but does not assert on it directly.

## Test/Build Signals
- `dg-do run` makes this a runtime numerical conformance test.
- Tolerances stay tight across the full grid, indicating the covered region is expected to be numerically stable.
- The negative and positive `k` sweeps provide coverage for sign-sensitive behavior.

