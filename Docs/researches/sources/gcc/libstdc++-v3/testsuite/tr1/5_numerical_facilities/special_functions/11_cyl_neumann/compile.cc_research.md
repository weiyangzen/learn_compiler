# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/11_cyl_neumann/compile.cc

## Purpose
This compile-only file checks that `<tr1/cmath>` exposes the namespace-qualified TR1 Neumann APIs. It is a public-interface smoke test.

## Important APIs/Data Structures
It calls `std::tr1::cyl_neumann`, `std::tr1::cyl_neumannf`, and `std::tr1::cyl_neumannl`. The inputs are one local set of `float`, `double`, and `long double` values.

## Control Flow
`test01` initializes representative arguments and issues the overload calls. There is no runtime entry point because the test condition is successful compilation.

## Dependencies
The only direct dependency is `<tr1/cmath>`. That header must provide the TR1 declarations inside `std::tr1`.

## Integration Points
This file guards the header-level contract for users of the C++ TR1 wrapper. It is the fast, interface-focused companion to the heavier runtime Neumann tests.

## Risks
No runtime semantics, ABI behavior, or link-time integration is exercised. The minimal call set also leaves other user-call patterns untested.

## Test/Build Signals
The file uses `dg-do compile`. A passing result means the namespace-qualified TR1 Neumann APIs are available and overload correctly.
