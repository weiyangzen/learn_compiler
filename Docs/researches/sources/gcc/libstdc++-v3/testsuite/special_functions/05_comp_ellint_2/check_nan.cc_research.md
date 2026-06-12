# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/05_comp_ellint_2/check_nan.cc

## Purpose
This runtime file checks NaN propagation for complete elliptic integral of the second kind.

## Important APIs/Data Structures
- `std::comp_ellint_2`, `std::comp_ellint_2f`, `std::comp_ellint_2l`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
- `test01()` passes NaN as `k` for `float`, `double`, and `long double`.
- It verifies all results are NaN.
- `main()` executes that test.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- IEEE option from DejaGNU

## Integration Points
- This file is the NaN-behavior check alongside the numeric reference and compile tests in `05_comp_ellint_2`.

## Risks
- No coverage for finite edge cases or singular-adjacent inputs.

## Test/Build Signals
- `dg-do run`
- `dg-add-options ieee`
- Every `std::isnan` assertion must pass.
