# Research: sources/linux/arch/powerpc/math-emu/mtfsf.c

## Purpose
Writes selected FPSCR fields from an FPR image according to the field mask argument and recomputes aggregate invalid/exception-summary bits.

## Important APIs/Data Structures
Important data are the incoming `FM` field mask, the computed per-field bitmask, the source register image `frB[1]`, and direct writes to `__FPU_FPSCR`.

## Control Flow
The helper expands `FM` into a bit mask, merges the selected source bits into FPSCR while clearing aggregate flags, recomputes `FPSCR_VX` and `FPSCR_FEX` from the detailed status and enable bits, stores the new FPSCR, and returns 0.

## Dependencies
Depends on `asm/sfp-machine.h` for FPSCR bit definitions and on the dispatcher to pass the right FPR pointer.

## Integration Points
Reached from `math.c` for `MTFSF` and built even in the reduced common object set.

## Risks
This file encodes FPSCR field packing rules directly in bit arithmetic, so it is easy to regress during cleanup. Any mismatch in recomputing `VX` or `FEX` would change exception delivery globally.

## Test/Build Signals
Build signal is strong because `mtfsf.o` is part of `math-emu-common-objs`, not just the full-emulation set.
