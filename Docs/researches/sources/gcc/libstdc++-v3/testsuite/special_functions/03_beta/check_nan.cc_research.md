# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/03_beta/check_nan.cc

## Purpose
This runtime test checks NaN propagation for `beta` when either input argument is NaN.

## Important APIs/Data Structures
- `std::beta`, `std::betaf`, `std::betal`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
- `test01()` uses NaN for the first argument and zero for the second.
- `test02()` uses a finite first argument and NaN for the second.
- Each test calls all three precision families and verifies NaN results.
- `main()` runs both tests.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- IEEE semantics are explicitly requested by DejaGNU options.

## Integration Points
- This is the domain/propagation companion to `check_value.cc` and the compile smoke tests in `03_beta`.

## Risks
- It only covers NaN propagation, not poles, infinities, or negative-argument behavior.
- Reliance on IEEE mode means portability outside the configured testsuite assumptions is not examined here.

## Test/Build Signals
- `dg-do run`
- `dg-add-options ieee`
- All `std::isnan` assertions must hold for both argument positions.
