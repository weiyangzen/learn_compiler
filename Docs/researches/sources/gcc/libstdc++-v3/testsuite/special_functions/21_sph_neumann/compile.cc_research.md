# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/21_sph_neumann/compile.cc

## Purpose
Checks that the `<cmath>` spherical Neumann overload set is declared and callable in C++ mode.

## Important APIs/Data Structures
The exercised APIs are `std::sph_neumann`, `std::sph_neumannf`, and `std::sph_neumannl` with `float`, `double`, and `long double` arguments.

## Control Flow
`test01` creates one order and three floating inputs, then forms all overload calls; no runtime assertions are present because compilation is the target behavior.

## Dependencies
It includes only `<cmath>` and relies on the testsuite driver plus `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This is the declaration-level companion to the value and NaN runtime tests for the same API family.

## Risks
It cannot detect wrong results or runtime domain handling, only signature visibility and overload resolution.

## Test/Build Signals
The `dg-do compile` directive under `c++11` is the sole build signal.
