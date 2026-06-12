# Research: sources/llvm-project/compiler-rt/lib/builtins/muldc3.c

## Purpose
Implements the double-precision complex multiplication libcall `__muldc3` for compiler-rt.

## Important APIs/Data Structures
Exports `COMPILER_RT_ABI Dcomplex __muldc3(double a, double b, double c, double d)`. Uses `Dcomplex` from `int_types.h` and math shims from `int_math.h` for finite/inf/nan/copysign handling.

## Control Flow
It computes real part `a*c - b*d` and imaginary part `a*d + b*c`. If either component is NaN, it applies the C complex multiply recovery rules: canonicalizes infinities, zeros NaN operands where needed, and may recompute with `CRT_INFINITY` to preserve infinite results.

## Dependencies
Defines `DOUBLE_PRECISION`, includes `int_lib.h` and `int_math.h`.

## Integration Points
Used by compiler-generated complex double multiplication operations when lowered to runtime libcalls.

## Risks
NaN/Inf recovery is subtle and must match language/runtime expectations. Reordering can alter signed zeros, infinities, and exception behavior.

## Test/Build Signals
Build signal is linking the complex multiplication builtin. Tests should cover finite products, signed zero combinations, one or more infinities, NaN operands, and mixed NaN/Inf recovery cases.
