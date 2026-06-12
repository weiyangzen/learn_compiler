# Research: sources/linux/arch/powerpc/math-emu/mtfsb0.c

## Purpose
Clears a selected FPSCR bit, except for the reserved bits the helper explicitly protects.

## Important APIs/Data Structures
Important API is `mtfsb0(int crbD)` and the direct mutation of `__FPU_FPSCR`.

## Control Flow
The helper checks whether `crbD` is one of the disallowed bit positions, clears the selected bit if not, and returns 0.

## Dependencies
Depends on direct FPSCR access from `asm/sfp-machine.h`.

## Integration Points
Reached from `math.c` for `MTFSB0`.

## Risks
The semantics are bit-position specific and easy to get wrong if the numbering convention changes. The explicit skip for bits 1 and 2 is a silent policy choice that callers must already understand.

## Test/Build Signals
Built only in full emulation mode.
