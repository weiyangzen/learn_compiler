# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/airy_bi/compile.cc

## Purpose
This compile-only test ensures Airy Bi overloads are declared and callable for the three standard floating-point types.

## Important APIs/Data Structures
It calls `__gnu_cxx::airy_bi`, `airy_bif`, and `airy_bil` using `float`, `double`, and `long double` sample inputs.

## Control Flow
`test01` declares representative values and invokes each overload family member. Compilation success is the only expected outcome.

## Dependencies
The source depends on `<cmath>` and the special-function feature macro.

## Integration Points
It guards API visibility and overload resolution for the Airy Bi extension before runtime tests validate semantics and accuracy.

## Risks
The file offers no behavioral validation beyond “this compiles.”

## Test/Build Signals
The source is marked `{ dg-do compile { target c++11 } }` with special-function enablement and strict-dialect skip directives.
