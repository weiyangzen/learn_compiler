# Research: sources/llvm-project/libc/src/__support/math/dmull.h

## Purpose
Provides a double-returning multiplication wrapper for long double input operands.

## Important APIs/Data Structures
Exports `LIBC_INLINE double dmull(long double x, long double y)`, delegating to `fputil::generic::mul<double>`.

## Control Flow
There is no local branching. The wrapper forwards operands to `fputil::generic::mul<double>`, which handles arithmetic, rounding to double, and exceptional cases.

## Dependencies
Depends on the relevant fputil generic arithmetic/FMA/sqrt helper and config macros.

## Integration Points
This is part of LLVM libc support for mixed-precision operations where a wider source type produces a double result.

## Risks
Local implementation risk is low; correctness depends on the shared fputil helper and on source-type availability. Mixed-precision rounding and exception behavior should not be reimplemented here.

## Test/Build Signals
Build signals are successful compilation for long double. Test signals should cover normal values, signed zeros, infinities, NaNs, domain cases for sqrt, and rounding of the double result.
