# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/02_assoc_legendre/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for `assoc_legendre` when the `x` argument is NaN.

## Important APIs/Data Structures
- `std::assoc_legendre`, `std::assoc_legendref`, `std::assoc_legendrel`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY` from `testsuite_hooks.h`

## Control Flow
- `test01()` creates NaN values for `float`, `double`, and `long double`.
- It uses fixed degree/order values `l = 2`, `m = 1`.
- The test calls each overload and asserts that every result is NaN.
- `main()` runs `test01()`.

## Dependencies
- `<cmath>` for the tested functions and `std::isnan`.
- `<testsuite_hooks.h>` for assertions.
- `numeric_limits` is used through `<cmath>`'s transitive includes in this file.

## Integration Points
- DejaGNU requires C++11, IEEE floating-point options, and the special-functions feature macro.
- This file complements value tests by checking domain-propagation semantics instead of reference accuracy.

## Risks
- Only NaN in the `x` parameter is tested; invalid `l`/`m` relationships and non-NaN domain edges are covered elsewhere or not at all.
- It assumes IEEE NaN behavior because of `dg-add-options ieee`.

## Test/Build Signals
- `dg-do run` means the binary must execute.
- `dg-add-options ieee` signals reliance on predictable NaN semantics.
- All five `VERIFY(std::isnan(...))` checks must pass.
