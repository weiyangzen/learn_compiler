# Research: sources/linux/arch/powerpc/math-emu/mffs.c

## Purpose
Moves the emulated FPSCR value into the destination FPR image for the `mffs` instruction.

## Important APIs/Data Structures
The only API is `mffs(u32 *frD)`, and the important data path is `frD[1] = __FPU_FPSCR`.

## Control Flow
The helper writes the current FPSCR into the low word of the destination register image and returns 0.

## Dependencies
Depends on direct FPSCR access from `asm/sfp-machine.h`.

## Integration Points
Selected by `math.c` for `MFFS`.

## Risks
Only the low word is written, so correctness relies on the surrounding register-image conventions or prior contents of `frD[0]`. If callers expect a fully initialized 64-bit pattern, this file is fragile.

## Test/Build Signals
Built only in full emulation mode.
