# Research: sources/linux/arch/parisc/math-emu/sfrem.c

## Purpose
Implements single-precision floating-point remainder for the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry point: `sgl_frem()`.
Key locals: normalized operands, operand exponents, `dest_exponent`, iterative subtract loop counter `stepcount`, and `roundup`, which records the parity-sensitive last-subtract decision.
The file relies on single-format macros for normalization, compare/subtract, sign inversion, and exponent wrapping.

## Control Flow
The function first resolves NaN, infinity, and zero-divisor semantics. It then preserves the dividend sign in `result`, normalizes denormal inputs, and computes how many subtract/shift steps are required to align the divisor against the dividend.
The main algorithm repeatedly subtracts the divisor while left-shifting the partial remainder, then applies a final half-way correction to choose the correctly rounded remainder sign and magnitude. The tail normalizes the remainder and handles underflow signaling if the exponent drops below the representable range.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`.
It depends on the common floating-point status macros and the single-format data-path helpers.

## Integration Points
Called from the PARISC FP dispatcher for remainder-style instructions. Its return behavior is important for modulo-like floating-point operations that cannot be reduced to simpler add/multiply helpers.

## Risks
Remainder semantics are subtle because the quotient is implicit and the sign can flip in tie cases. The iterative subtract logic and the special handling for ratios near `1/2` are easy places for off-by-one errors.

## Test/Build Signals
Build signal: compile success of the iterative subtract path.
Behavioral signals: exact zero remainder cases, infinity/zero invalid cases, half-way rounding behavior, and tiny remainders that underflow into denormal or trapped results.
