# Research: sources/linux/arch/powerpc/math-emu/fcmpu.c

## Purpose
Implements unordered floating-point compare, updating FPSCR and CR comparison fields without raising the ordered-compare invalid flag for NaNs.

## Important APIs/Data Structures
Uses the same compare-code lookup table and direct `__FPU_FPSCR` / CR updates as `fcmpo.c`, but omits the explicit `VXVC` injection.

## Control Flow
The function unpacks A and B, computes the compare result with `FP_CMP_D`, maps it through `code[]`, updates FPSCR bits 12-16 and the chosen CR field, and returns 0.

## Dependencies
Depends on soft-fp double support and direct FPSCR access.

## Integration Points
Reached from `math.c` for `FCMPU`.

## Risks
The return value differs from most arithmetic leaf helpers because it returns 0 instead of `FP_CUR_EXCEPTIONS`; if future soft-fp compare code begins surfacing meaningful exception bits, they would currently be dropped here.

## Test/Build Signals
Built only with full emulation.
