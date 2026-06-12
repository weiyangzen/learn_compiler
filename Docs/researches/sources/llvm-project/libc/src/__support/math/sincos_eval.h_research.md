# Research: sources/llvm-project/libc/src/__support/math/sincos_eval.h

## Purpose
`sincos_eval.h` evaluates sine and cosine polynomials for already range-reduced double-precision arguments. It is the local approximation kernel used after range reduction by double trigonometric functions.

## Important APIs/Data Structures
The file defines `sincos_eval(const DoubleDouble &u, DoubleDouble &sin_u, DoubleDouble &cos_u)` and a Float128 overload for accurate fallback. It uses `DoubleDouble`, `DyadicFloat<128>`, polynomial coefficients, and multiply-add routines.

## Control Flow
For a small residual `u`, the double-double path evaluates polynomial approximations for `sin(u)` and `cos(u)` and returns an error bound used by Ziv tests in callers. The Float128 path recomputes the same local functions at higher precision when the fast interval cannot decide rounding.

## Dependencies
Dependencies are `PolyEval`, `double_double`, `dyadic_float`, `multiply_add`, integer literals, and config macros.

## Integration Points
`sin.h` and `sincos.h` call this file after range reduction. Its returned error bound is part of the caller's correctness contract, not just a performance detail.

## Risks
Coefficient accuracy and error-bound accounting are critical; too-small an error estimate can produce wrong rounding, while too-large an estimate causes unnecessary accurate passes. FMA-specific code paths can alter polynomial evaluation error.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Kernel validation should compare reduced arguments against high-precision references and include caller-level tests that force both successful and failed Ziv intervals.
