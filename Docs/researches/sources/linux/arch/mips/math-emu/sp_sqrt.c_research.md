# Research: sources/linux/arch/mips/math-emu/sp_sqrt.c

## Purpose
This file implements single-precision square root for the software FP emulator.

## Important APIs/Data Structures
The exported routine is `ieee754sp_sqrt()`. It works largely on the raw 32-bit representation after the initial class decode and uses the shared exception-state helpers for invalid and inexact conditions.

## Control Flow
The helper first handles NaN, infinity, zero, and negative-input special cases, then normalizes the operand's exponent and mantissa into a form suitable for a classic bit-by-bit integer square-root algorithm. It iteratively builds the root, tracks whether any remainder survived, and adjusts the final mantissa according to the current rounding mode before writing the result back into the operand union.

## Dependencies
It depends on the shared SP classification macros and the common exception-state helpers in the IEEE754 core. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
This is the scalar `SQRT.S` execution path used by the emulated CP1 instruction set, distinct from the common formatter-heavy add/sub/mul/div routines because it constructs the result directly from the integer square-root algorithm.

## Risks
Square root has many easy-to-miss edge cases: negative finite inputs must raise invalid and return indefinite, exactness must be detected from the remainder, and rounding has to be applied after the bitwise root construction. Direct manipulation of the raw bit layout also makes the code more brittle than the usual explode/format pattern.

## Test/Build Signals
Build signals are successful compilation against the SP headers. Runtime confidence comes from correct results for perfect squares, subnormals, negative inputs, and inexact roots under different rounding modes.
