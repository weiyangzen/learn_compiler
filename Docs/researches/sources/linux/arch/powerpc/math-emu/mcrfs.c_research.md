# Research: sources/linux/arch/powerpc/math-emu/mcrfs.c

## Purpose
Moves one FPSCR field into a CR field and clears the corresponding FPSCR exception bits.

## Important APIs/Data Structures
Important APIs/data are `mcrfs(u32 *ccr, u32 crfD, u32 crfS)`, the `clear` mask computation, and direct reads/writes of `__FPU_FPSCR` and the caller-provided CR value.

## Control Flow
The helper computes which 4-bit FPSCR field to read and which bits to clear, handles the special `crfS == 0` mask rule, copies the field into the selected CR field, clears the FPSCR bits, and returns 0.

## Dependencies
Depends on `asm/sfp-machine.h` for `__FPU_FPSCR` and on the dispatcher to supply a CR pointer.

## Integration Points
Reached from `math.c` for the `MCRFS` opcode.

## Risks
Because the operation mixes FPSCR field numbering with CR field numbering, bit-position mistakes are easy to introduce. The special handling for field 0 also deserves extra care during changes.

## Test/Build Signals
Built only with full emulation.
