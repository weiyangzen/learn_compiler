# Research: sources/linux/arch/powerpc/math-emu/fmsubs.c

## Purpose
Single-result multiply-subtract helper that mirrors `fmsub.c` and packs the architectural single-precision result.

## Important APIs/Data Structures
Important APIs are the same as `fmsub.c`, with the result emitted through `__FP_PACK_DS`.

## Control Flow
The helper unpacks operands, performs the same invalid checks and multiply/subtract staging as the double form, then packs as single and returns exception bits.

## Dependencies
Depends on soft-fp double and single helpers.

## Integration Points
Reached from `math.c` for `FMSUBS`.

## Risks
Maintenance risk is dominated by keeping the sign and exceptional-case policy aligned with `fmsub.c` while still packing as single.

## Test/Build Signals
Built only for full emulation.
