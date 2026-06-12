# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/07_cyl_bessel_i/check_nan.cc

## Purpose
This runtime file verifies NaN propagation for modified cylindrical Bessel function `I_nu(x)` when either `x` or `nu` is NaN.

## Important APIs/Data Structures
- `std::cyl_bessel_i`, `std::cyl_bessel_if`, `std::cyl_bessel_il`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
- `test01()` uses finite order and NaN argument `x`.
- `test02()` uses finite `x` and NaN order `nu`.
- Each helper checks all three floating-point precisions.
- `main()` runs both tests.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- IEEE test options

## Integration Points
- The DejaGNU metadata prunes warnings about `tgammal` precision, implying the implementation path may emit platform-specific warnings indirectly even though this file only calls Bessel APIs.
- This test complements the large value test and zero-input regression test.

## Risks
- It does not cover infinities, negative `x`, or special orders beyond NaN propagation.

## Test/Build Signals
- `dg-do run`
- `dg-add-options ieee`
- `dg-prune-output` suppresses a known warning pattern during test execution.
