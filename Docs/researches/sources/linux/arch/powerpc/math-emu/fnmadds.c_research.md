# Research: sources/linux/arch/powerpc/math-emu/fnmadds.c

## Purpose
Single-result negated multiply-add helper with the same explicit invalid handling as `fnmadd.c` and a final single-precision pack.

## Important APIs/Data Structures
Uses unpacked double intermediates and inverts the final non-NaN sign bit before `__FP_PACK_DS`.

## Control Flow
The helper follows the `fnmadd.c` sequence, then rounds/packs to the single-result destination encoding and returns exceptions.

## Dependencies
Depends on `soft-fp`, `double.h`, and `single.h`.

## Integration Points
Selected for `FNMADDS` by the dispatcher.

## Risks
The output sign inversion and single-result rounding are both easy to regress if this family is ever deduplicated mechanically.

## Test/Build Signals
Compiled only with full emulation.
