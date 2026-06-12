# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/18_riemann_zeta/check_nan.cc

## Purpose
This runtime test verifies that `riemann_zeta` propagates quiet NaN inputs through all exposed overloads.

## Important APIs/Data Structures
- `std::riemann_zeta`, `std::riemann_zetaf`, `std::riemann_zetal`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- `VERIFY`

## Control Flow
`test01()` constructs NaNs in three floating formats, calls the generic and typed zeta APIs, and verifies that every result is NaN. `main()` runs the test.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- `dg-do run { target c++11 }`
- `dg-require-c-std ""`, `dg-add-options ieee`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file supplies special-value behavior coverage for the zeta function and sits beside compile-only and accuracy tests in the same directory.

## Risks
- Only NaN propagation is checked.
- The file does not probe the pole near `s = 1`, negative arguments, or reflection-related edge cases.

## Test/Build Signals
- Expected action: successful execution with all `std::isnan` verifications passing.
- Failure indicates overload inconsistency or domain-handling bugs.
