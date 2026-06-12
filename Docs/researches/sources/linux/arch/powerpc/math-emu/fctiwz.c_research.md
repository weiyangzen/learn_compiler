# Research: sources/linux/arch/powerpc/math-emu/fctiwz.c

## Purpose
Implements convert-to-integer-word with round-toward-zero by temporarily overriding FPSCR rounding bits around the soft-fp conversion.

## Important APIs/Data Structures
Important data are the saved `fpscr` value, the temporary `FP_RND_ZERO` override, `FP_UNPACK_DP`, and `FP_TO_INT_D`.

## Control Flow
The helper saves FPSCR, forces the rounding mode to zero, unpacks and converts the source, writes the integer into `frD[1]`, restores FPSCR, and returns 0.

## Dependencies
Depends on soft-fp double support and direct FPSCR access.

## Integration Points
Dispatched from `math.c` for `FCTIWZ`.

## Risks
As with `fctiw.c`, exceptions are not returned even though soft-fp conversion may produce them. Any future change to FPSCR layout would also make the manual save/restore of low rounding bits fragile.

## Test/Build Signals
Compiled only with full emulation.
