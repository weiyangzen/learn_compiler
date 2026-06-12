# Research: sources/linux/arch/powerpc/math-emu/fdivs.c

## Purpose
Performs software divide for the single-result `fdivs` instruction while still using double-format operand decoding and explicit PowerPC exception handling.

## Important APIs/Data Structures
Uses the same special-case flagging as `fdiv.c`, but the result is packed with `__FP_PACK_DS` into single precision.

## Control Flow
The helper unpacks the operands, sets invalid or divide-by-zero flags as needed, optionally returns early if divide-by-zero is trapping, executes `FP_DIV_D`, packs as single, and returns exception bits.

## Dependencies
Depends on `asm/sfp-machine.h`, `soft-fp`, `double.h`, and `single.h`.

## Integration Points
Reached from `math.c` for `FDIVS`.

## Risks
This code duplicates the explicit exceptional-case policy from `fdiv.c`, so drift between the double and single-result forms is a maintenance risk.

## Test/Build Signals
Compiled only in full emulation mode.
