# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/14_expint/compile.cc

## Purpose
This compile-only test verifies that the C++ special-function declarations for `expint` are reachable from `<cmath>` and accept `float`, `double`, and `long double`.

## Important APIs/Data Structures
- `std::expint`, `std::expintf`, `std::expintl`
- Three local scalar inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` initializes representative finite inputs and calls each overload form. There is no runtime logic beyond compilation.

## Dependencies
- `<cmath>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file is the simplest interface contract for the `14_expint` directory. It ensures later runtime tests are not failing due to missing declarations.

## Risks
- Does not validate results or error handling.
- Exercises only a single value per type and no mixed-type overload resolution.

## Test/Build Signals
- Expected action: compile cleanly.
- Failure indicates incorrect or missing declarations in the `<cmath>` interface.
