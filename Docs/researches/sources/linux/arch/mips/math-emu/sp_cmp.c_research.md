# Research: sources/linux/arch/mips/math-emu/sp_cmp.c

## Purpose
This file implements single-precision floating-point comparison semantics for the MIPS software FPU, including ordered, unordered, signaling, and quiet compare variants.

## Important APIs/Data Structures
The exported helper is `ieee754sp_cmp(union ieee754sp x, union ieee754sp y, int cmp, int sig)`. The `cmp` bitmask uses `IEEE754_CLT`, `IEEE754_CEQ`, `IEEE754_CGT`, and `IEEE754_CUN`, while `sig` requests invalid-operation signaling on NaN input.

## Control Flow
The function explodes and optionally flushes both operands, clears exception state, then short-circuits NaN cases: signaling NaNs or explicitly signaling compares raise `IEEE754_INVALID_OPERATION`, and the return value becomes the unordered bit of the compare mask. For non-NaN inputs it reinterprets the operand bits into an ordering-friendly signed-integer space and evaluates less/equal/greater against the mask.

## Dependencies
It depends on shared classification and denormal-flush helpers plus the compare-op bit definitions from `ieee754.h`. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
This helper underpins the many `cmp.*.s` instruction variants that the CP1 emulator decodes, and its exception behavior feeds the same emulated CSR flags surfaced elsewhere in math-emu.

## Risks
Comparison correctness depends on exact NaN signaling rules and on the integer transformation used to impose IEEE754 ordering on raw bits. A subtle mistake would break condition-code setting without necessarily showing up as a conventional arithmetic mismatch.

## Test/Build Signals
Build signals are straightforward compilation and linkage. Runtime signals are correct compare results and invalid-operation flagging for ordered, unordered, and signaling compare instruction variants.
