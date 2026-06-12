# Research: sources/linux/arch/mips/math-emu/dp_sub.c

## Purpose
- Implements software double-precision subtraction.

## Important APIs/Data Structures
- `ieee754dp_sub()` is structurally similar to addition but flips the second operand sign and preserves IEEE754 corner-case semantics for signed zero and infinities.
- The function uses the shared double-precision decomposition, denormal, sticky-shift, and formatting helpers.

## Control Flow
- It first handles NaN, infinity, and zero special cases, then aligns mantissas, performs add-or-subtract depending on effective signs, normalizes the non-zero result, and formats it.

## Dependencies
- Depends on the core IEEE754 helper macros and exception-state helpers.

## Integration Points
- Used directly by `cp1emu.c` for `sub.d` and indirectly by helpers such as `dp_simple.c`.

## Risks
- Signed-zero rules and cancellation paths are easy to regress because subtraction often produces tiny or exact-zero results.

## Test/Build Signals
- Coverage should include equal operands, opposite infinities, denormals, cancellation, and signed-zero outcomes under different rounding modes.
