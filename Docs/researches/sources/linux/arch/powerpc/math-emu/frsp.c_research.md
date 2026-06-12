# Research: sources/linux/arch/powerpc/math-emu/frsp.c

## Purpose
Rounds a double-precision source to single precision and stores the architected single-format value into the destination FPR slot.

## Important APIs/Data Structures
Uses `FP_UNPACK_DP` and `__FP_PACK_DS` rather than a separate arithmetic operation. The important data path is double-format unpacked input `B` packed into single-result register encoding.

## Control Flow
The function unpacks the source double, immediately packs it as single precision into `frD`, and returns `FP_CUR_EXCEPTIONS` so rounding/inexact state can be recorded upstream.

## Dependencies
Depends on `soft-fp`, `double.h`, and `single.h`.

## Integration Points
Reached from `math.c` for `FRSP`.

## Risks
The helper looks simple, but all numerical behavior is concentrated in the pack macro, so soft-fp configuration changes directly affect visible results.

## Test/Build Signals
Built in full emulation mode.
