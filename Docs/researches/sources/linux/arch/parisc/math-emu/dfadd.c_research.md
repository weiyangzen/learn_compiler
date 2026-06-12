# Research: sources/linux/arch/parisc/math-emu/dfadd.c

## Purpose
- Emulates double-precision floating-point addition for PA-RISC instructions trapped into the math emulator.
- Handles IEEE-style special values, operand alignment, normalization, rounding, overflow, and underflow signaling through the shared macro layer.

## Important APIs/Data Structures
- `dbl_fadd(dbl_floating_point *leftptr, dbl_floating_point *rightptr, dbl_floating_point *dstptr, unsigned int *status)` is the file’s sole operation.
- Uses `dbl_floating_point` two-word payloads plus many `Dbl_*` macros from `dbl_float.h` for bit inspection, arithmetic, normalization, and result construction.
- Tracks extra precision in the local `extent` word, which carries guard/round/sticky information during alignment and subtraction normalization.
- Reads trap-enable and rounding state through the status-register macros from `float.h`.

## Control Flow
- The function first loads operands locally and resolves NaN/infinity cases, including opposite-signed infinity invalid operations and signaling-NaN quieting.
- For finite inputs, it compares magnitudes, swaps operands if needed so the left side is not smaller, then separates the denormal/zero handling path from the normalized path.
- If the signs differ, it subtracts aligned magnitudes and may enter a long normalization path that left-shifts the result, consults the extension bits, detects exact cancellation to signed zero, and optionally reports underflow.
- If the signs match, it adds magnitudes and only needs a simple pre-normalization step when the hidden-overflow bit is set.
- Final rounding uses the `extent` bits and `Rounding_mode()`, then the function either returns an overflow/underflow exception code, sets flags, or stores the finished exponent/mantissa into `dstptr`.

## Dependencies
- Includes `float.h` and `dbl_float.h`.
- Heavily depends on shared macros such as `Dbl_right_align`, `Dbl_subtract_withextension`, `Dbl_normalize`, `Dbl_fix_overshift`, and `Dbl_setoverflow`.

## Integration Points
- This routine is one opcode handler that `fpudispatch` can call when `decode_exc.c` emulates an unimplemented PA-RISC double-add instruction.
- Shares status flag conventions and result encodings with the rest of the emulator arithmetic family.

## Risks
- The subtraction path is intricate because it mixes result normalization with extension-bit bookkeeping and special exact-zero handling.
- Correctness depends on the shared macros’ assumptions about hidden bits, exponent wrapping, and shift ranges.
- The function uses old-style implicit `int` return syntax, so it relies on the permissive build flags from the local Makefile.

## Test/Build Signals
- Build signals are successful compilation despite the K&R-era function definition style.
- Runtime confirmation comes from correct results on mixed-sign adds, denormal inputs, exact cancellation, and overflow/underflow boundary cases.
- Regressions would show up as wrong signed zero selection, misrounded near-cancellation results, or incorrect trap-vs-flag behavior.
