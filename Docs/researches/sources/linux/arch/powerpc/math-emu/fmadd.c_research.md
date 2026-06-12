# Research: sources/linux/arch/powerpc/math-emu/fmadd.c

## Purpose
Implements double-precision fused multiply-add style emulation by multiplying A and C, then adding B, while explicitly flagging PowerPC invalid cases.

## Important APIs/Data Structures
Important soft-fp state is held in unpacked operands A/B/C, temporary product T, and result R. Manual invalid handling uses `EFLAG_VXIMZ` for `inf * 0` cases and `EFLAG_VXISI` when infinities of opposite signs are combined in the add stage.

## Control Flow
The helper unpacks all inputs, raises invalid if A and C form `inf * 0`, computes `T = A * C`, raises `VXISI` if `T` and `B` are opposite-signed infinities, adds `T + B`, packs the double result, and returns exception flags.

## Dependencies
Depends on `soft-fp`, `double.h`, and FPSCR flag definitions from `asm/sfp-machine.h`.

## Integration Points
Dispatched from `math.c` for `FMADD`.

## Risks
The explicit invalid-case checks are architecture policy, not generic arithmetic, so they are easy to break during refactoring. The operation also is not a hardware fused primitive here; it depends on soft-fp macro behavior.

## Test/Build Signals
Built in full emulation mode.
