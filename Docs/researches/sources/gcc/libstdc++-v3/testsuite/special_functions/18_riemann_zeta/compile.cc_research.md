# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/18_riemann_zeta/compile.cc

## Purpose
This compile-only test checks that `std::riemann_zeta` and its `f`/`l` variants are declared in `<cmath>` when special functions are enabled.

## Important APIs/Data Structures
- `std::riemann_zeta`, `std::riemann_zetaf`, `std::riemann_zetal`
- Representative inputs `xf`, `xd`, `xl`

## Control Flow
`test01()` initializes one finite value per floating type, calls each overload, and returns. The test passes if compilation succeeds.

## Dependencies
- `<cmath>`
- `dg-do compile { target c++11 }`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file is the surface-level declaration check backing the more expensive runtime zeta tests.

## Risks
- No value or edge-case checking.
- Only single-type direct calls are exercised.

## Test/Build Signals
- Expected action: compile successfully.
- Failure indicates missing or malformed public declarations.
