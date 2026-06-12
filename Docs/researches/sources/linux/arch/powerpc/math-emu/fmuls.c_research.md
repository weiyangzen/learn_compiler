# Research: sources/linux/arch/powerpc/math-emu/fmuls.c

## Purpose
Multiplies two emulated doubles and stores the architected single-precision result, including explicit invalid detection for infinity-times-zero.

## Important APIs/Data Structures
Important operations are `FP_MUL_D`, manual `EFLAG_VXIMZ` setting, and `__FP_PACK_DS` single-result packing.

## Control Flow
The helper unpacks both operands, raises invalid for the `inf/zero` combinations, multiplies, packs the single-format result, and returns soft-fp exception bits.

## Dependencies
Depends on the same soft-fp double/single headers as the other single-result arithmetic helpers.

## Integration Points
Selected by `math.c` for `FMULS`.

## Risks
Like `fadds.c`, the main risk is that the internal precision and external packed precision differ. Future cleanups that look for code deduplication could accidentally erase the explicit invalid-case check.

## Test/Build Signals
Built only for full emulation.
