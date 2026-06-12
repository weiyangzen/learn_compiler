# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/02_assoc_legendre/check_value.cc

## Purpose
This file is a runtime numeric-accuracy test for `std::tr1::assoc_legendre`. It compares libstdc++ results against large reference tables generated from GNU Scientific Library data and rejects implementations whose maximum observed relative error exceeds the file-specific tolerances.

## Important APIs/Data Structures
- Reference rows are stored as `testcase_assoc_legendre<double>` arrays such as `data001`, each paired with a `tolerNNN` threshold.
- A templated `test` helper computes `max_abs_diff` and `max_abs_frac` across one dataset before asserting the tolerance bound.
- The concrete function under test is `std::tr1::assoc_legendre` called inside the inner loop for every reference row.

## Control Flow
- The top of the file is dominated by precomputed datasets and tolerance constants.
- The templated `test` helper iterates each dataset, evaluates the special function, and tracks the largest absolute and fractional errors while ignoring near-zero divisors using `epsilon()`-scaled guards.
- `main` runs 36 dataset groups in sequence, so the pass/fail result aggregates many parameter combinations rather than a single spot-check.

## Dependencies
- Depends on `<tr1/cmath>` for the implementation under test and `<limits>` for machine epsilon.
- Includes `specfun_testcase.h` for the testcase struct definitions that mirror the dataset shape.
- Uses `testsuite_hooks.h` in normal mode, or a local debug `VERIFY` macro when `__TEST_DEBUG` is enabled.

## Integration Points
- This is the heavy behavioral oracle for the special-function family; compile-only and NaN tests cover interface/domain aspects separately.
- The `-D__STDCPP_WANT_MATH_SPEC_FUNCS__` build flag explicitly opts in to the C++11 special-function declarations that back the TR1 compatibility surface. The assoc_legendre value test also disables FP contraction to stabilize numeric comparison.

## Risks
- The datasets are fixed snapshots, so they do not explore every possible argument combination or extreme-range corner case.
- Tolerance-based tests can miss low-frequency regressions if the chosen reference grid does not trigger them, and they depend on stable floating-point evaluation modes.

## Test/Build Signals
- Contains `dg-do run { target c++11 }`, so the file is compiled and executed in C++11 mode.
- Uses `dg-options` to enable the special-function API surface; value tests also add function-specific floating-point controls where needed.
