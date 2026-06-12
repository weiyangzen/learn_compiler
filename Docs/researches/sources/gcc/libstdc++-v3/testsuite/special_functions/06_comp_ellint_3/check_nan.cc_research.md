# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/06_comp_ellint_3/check_nan.cc

## Purpose
This runtime test checks NaN propagation for complete elliptic integral of the third kind when either parameter is NaN.

## Important APIs/Data Structures
- `std::comp_ellint_3`, `std::comp_ellint_3f`, `std::comp_ellint_3l`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
- `test01()` supplies NaN as `k` and finite `nu = 0`.
- `test02()` supplies finite `k = 1` and NaN as `nu`.
- Each test checks all three precision families.
- `main()` runs both helper functions.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- IEEE-mode DejaGNU options

## Integration Points
- This test covers argument-propagation semantics for a two-parameter special function and complements `check_value.cc` plus `pr66689.cc`.

## Risks
- It does not test finite invalid domains or pole-like behavior.

## Test/Build Signals
- `dg-do run`
- `dg-add-options ieee`
- All NaN assertions must succeed for both argument positions.
