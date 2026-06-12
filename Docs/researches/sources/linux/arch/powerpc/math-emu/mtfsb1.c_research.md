# Research: sources/linux/arch/powerpc/math-emu/mtfsb1.c

## Purpose
Sets a selected FPSCR bit, again skipping the reserved positions that this helper refuses to touch.

## Important APIs/Data Structures
Uses the same `crbD` bit-number interface and direct `__FPU_FPSCR` mutation as `mtfsb0.c`.

## Control Flow
The helper validates the bit index against the reserved pair, sets the requested bit when allowed, and returns 0.

## Dependencies
Depends on direct FPSCR access from `asm/sfp-machine.h`.

## Integration Points
Dispatched by `math.c` for `MTFSB1`.

## Risks
Bit numbering and reserved-field assumptions are the main risk. The implementation is intentionally tiny, so any semantic change would need to be driven by the ISA spec rather than by local inference.

## Test/Build Signals
Built only with full emulation.
