# Research: sources/llvm-project/compiler-rt/lib/builtins/divsf3.c

## Purpose
Implements single precision IEEE-754 soft-float division helper `__divsf3`.

## Important APIs/Data Structures
Defines `SINGLE_PRECISION` and iteration-count macros before including `fp_div_impl.inc`. The public wrapper returns `__divXf3__(a, b)` and single/double variants conditionally expose ARM EABI aliases.

## Control Flow
The included division engine handles NaN, infinity, zero, and denormal cases, normalizes operands, estimates the reciprocal, refines it with Newton-Raphson iterations, rounds to nearest-even, and applies the quotient sign.

## Dependencies
Depends on the listed `fp_div_impl.inc`, which itself uses `fp_lib.h` precision definitions.

## Integration Points
Used by soft-float lowering for `/` on targets without hardware support or when ABI requires compiler-rt symbols.

## Risks
Rounding, subnormal normalization, and exception-like edge cases are sensitive. Iteration macro changes affect precision and performance.

## Test/Build Signals
Build signal is successful specialization for `SINGLE_PRECISION` and export of `__divsf3`. Tests should cover NaNs, infinities, signed zeros, subnormals, normal ratios, and halfway rounding cases.
