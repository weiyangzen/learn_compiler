# Research: sources/linux/arch/powerpc/math-emu/stfiwx.c

## Purpose
Stores the low 32-bit integer word from an FPR image to user memory for the `stfiwx` instruction.

## Important APIs/Data Structures
The only API is `stfiwx(u32 *frS, void *ea)`, and the important data convention is that `frS[1]` holds the word to be stored.

## Control Flow
The helper copies `frS[1]` to user memory with `copy_to_user` and returns `-EFAULT` or 0.

## Dependencies
Depends on uaccess and the FPR word layout expected by the math emulation code.

## Integration Points
Selected by `math.c` for `STFIWX`.

## Risks
Correctness depends on the register-image layout remaining stable. If the integer conversion helpers or FPR packing conventions change, this leaf could start storing the wrong half-word silently.

## Test/Build Signals
Built only in full emulation mode.
