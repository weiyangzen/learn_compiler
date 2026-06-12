# Research: sources/linux/arch/powerpc/math-emu/mtfsfi.c

## Purpose
Writes one immediate 4-bit value into a selected FPSCR field.

## Important APIs/Data Structures
Important APIs/data are `mtfsfi(unsigned int crfD, unsigned int IMM)`, the field mask choice, and direct `__FPU_FPSCR` bit updates.

## Control Flow
The helper computes the writable mask for the target field, clears that field in FPSCR, inserts the low four bits of the immediate, and returns 0.

## Dependencies
Depends on direct FPSCR access from `asm/sfp-machine.h`.

## Integration Points
Dispatched by `math.c` for `MTFSFI` and also built in the reduced common set.

## Risks
The special mask for field 0 is the main semantic trap; future changes that treat all fields uniformly would be wrong.

## Test/Build Signals
Part of `math-emu-common-objs`, so it is present even when only a reduced emulation subset is configured.
