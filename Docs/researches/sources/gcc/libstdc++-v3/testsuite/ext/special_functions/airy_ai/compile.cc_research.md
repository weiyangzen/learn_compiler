# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/airy_ai/compile.cc

## Purpose
This compile-only test ensures the Airy Ai special-function overload set is declared and callable for `float`, `double`, and `long double`.

## Important APIs/Data Structures
It calls `__gnu_cxx::airy_ai`, `airy_aif`, and `airy_ail` with sample floating-point values.

## Control Flow
`test01` declares one value of each floating-point type and invokes the corresponding overloads; compilation success is the assertion.

## Dependencies
The source depends on `<cmath>` and the special-function feature macro supplied by dg options.

## Integration Points
It validates declaration visibility and overload resolution for libstdc++ extension special functions before runtime correctness tests execute.

## Risks
No values are checked, so this file only catches signature or namespace regressions.

## Test/Build Signals
The file is marked `{ dg-do compile { target c++11 } }`, built with `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`, and skipped in strict dialects.
