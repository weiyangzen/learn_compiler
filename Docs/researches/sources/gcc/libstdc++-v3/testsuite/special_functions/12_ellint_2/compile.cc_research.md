# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/12_ellint_2/compile.cc

## Purpose
This compile-only test ensures the `<cmath>` declarations for `std::ellint_2` are visible and callable.

## Important APIs and Data Structures
- `std::ellint_2`, `std::ellint_2f`, and `std::ellint_2l`.
- `std::atan2` is used to create a typed amplitude input.

## Control Flow
`test01()` builds typed `k` and `phi` values and calls each overload once. The test passes if the source compiles cleanly.

## Dependencies
- `<cmath>`.
- C++11 compile-mode DejaGNU harness.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This is the declaration-availability companion to the runtime `ellint_2` checks.

## Risks
- It gives no signal about runtime correctness or ABI.
- Mixed-type calls are not represented.

## Test/Build Signals
- Successful compilation of the `std::` overloads is the only intended signal.

