# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/13_ellint_2/check_nan.cc

## Purpose
This file checks NaN propagation for the incomplete elliptic integral of the second kind. It ensures NaN in either input parameter flows through the TR1 API.

## Important APIs/Data Structures
The tested entry points are `std::tr1::ellint_2`, `std::tr1::ellint_2f`, `std::tr1::ellint_2l`, and `std::tr1::isnan`. Finite amplitudes are produced with `atan2`, and NaN values come from `std::numeric_limits<T>::quiet_NaN()`.

## Control Flow
`test01` supplies NaN for `k` and finite `phi`; `test02` supplies finite `k` and NaN `phi`. Both tests evaluate the overload family and assert NaN results, and `main` runs them back to back.

## Dependencies
It includes `<tr1/cmath>` and `<testsuite_hooks.h>`, and requests IEEE options through DejaGnu. The file relies on standard quiet-NaN semantics for all floating-point types.

## Integration Points
This is the exceptional-value semantic test paired with the accuracy and compile-only tests for `ellint_2`. It checks behavior at the API boundary rather than numerical agreement against reference tables.

## Risks
Only NaN cases are covered; branch behavior for other exceptional inputs is not. The test also assumes the target's `atan2` and classification functions are trustworthy enough to use as setup utilities.

## Test/Build Signals
The file runs with IEEE-oriented options and a normal `main`. A passing result means NaN propagates through every checked overload path.
