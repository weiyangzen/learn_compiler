# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_mul_impl.inc

## Purpose
Generic soft-float multiplication implementation for compiler-rt binary floating-point builtins using round-to-nearest, ties-to-even.

## Important APIs/Data Structures
Defines static inline `__mulXf3__(fp_t a, fp_t b)`. It uses `fp_lib.h` representation helpers, `wideMultiply`, `normalize`, `wideLeftShift`, `wideRightShiftWithSticky`, and constants such as `signBit`, `implicitBit`, `infRep`, and `qnanRep`.

## Control Flow
The function classifies operands for zero, denormal, infinity, and NaN. It quiets NaNs, handles infinity/zero invalid products, renormalizes denormals, multiplies significands with an exponent-aligned wide multiply, normalizes the product, handles overflow/underflow, inserts sign/exponent, and performs final tie-to-even rounding from the low product word.

## Dependencies
Includes `fp_lib.h`; concrete wrappers define the active precision before including it.

## Integration Points
Used by concrete builtins such as `muldf3.c` and analogous single/quad implementations. It provides the compiler libcall body for targets lacking hardware support or requiring runtime helper symbols.

## Risks
Rounding and sticky-bit correctness are fragile. Special-case ordering matters for NaN payloads and infinity times zero. Wide multiply implementation quality directly affects all precisions.

## Test/Build Signals
Build signal is successful compilation of precision wrappers. Tests should include all IEEE classes, denormal products, exact and half-way rounding, overflow to infinity, underflow to signed zero/denormal, and NaN quieting.
