# Research: sources/llvm-project/libc/src/__support/math/dmulf128.h

## Purpose
Provides a double-returning multiplication wrapper for float128 input operands.

## Important APIs/Data Structures
Exports `LIBC_INLINE double dmulf128(float128 x, float128 y)`, delegating to `fputil::generic::mul<double>`.

## Control Flow
There is no local branching. The wrapper forwards operands to `fputil::generic::mul<double>`, which handles arithmetic, rounding to double, and exceptional cases.

## Dependencies
Depends on the relevant fputil generic arithmetic/FMA/sqrt helper and config macros. It includes the `float128` type header.

## Integration Points
This is part of LLVM libc support for mixed-precision operations where a wider source type produces a double result.

## Risks
Local implementation risk is low; correctness depends on the shared fputil helper and on source-type availability. Mixed-precision rounding and exception behavior should not be reimplemented here.

## Test/Build Signals
Build signals are successful compilation for float128. Test signals should cover normal values, signed zeros, infinities, NaNs, domain cases for sqrt, and rounding of the double result.
