# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/20_sph_legendre/compile.cc

## Purpose
Provides a compile-only smoke test for the C++ overload set of spherical Legendre functions declared in `<cmath>`.

## Important APIs/Data Structures
The test exercises `std::sph_legendre`, `std::sph_legendref`, and `std::sph_legendrel` with `float`, `double`, and `long double` arguments.

## Control Flow
`test01` creates representative angle values plus `l` and `m`, then forms each overload call without checking results because successful compilation is the whole contract.

## Dependencies
It only includes `<cmath>` and relies on the testsuite driver plus the `__STDCPP_WANT_MATH_SPEC_FUNCS__` feature-enable macro.

## Integration Points
This file confirms the standard namespace API surface that other runtime math tests assume is available.

## Risks
Because it never executes, it cannot detect numeric or domain-behavior bugs; it only catches declaration, namespace, and overload-resolution regressions.

## Test/Build Signals
The `dg-do compile` directive and `c++11` target mean the main signal is whether the translation unit compiles cleanly with special math functions enabled.
