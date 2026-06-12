# Research: sources/linux/arch/powerpc/math-emu/fmadds.c

## Purpose
Single-result variant of `fmadd`: computes the fused-style multiply-add with double-format intermediates and packs the final result as single precision.

## Important APIs/Data Structures
Uses the same unpacked A/B/C/T/R double state as `fmadd.c`, but finishes with `__FP_PACK_DS`.

## Control Flow
Control flow mirrors the double-result form: explicit invalid checks, multiply, infinity-add check, add, single-result packing, return exception bits.

## Dependencies
Depends on `double.h`, `single.h`, and `soft-fp`.

## Integration Points
Dispatched for `FMADDS`.

## Risks
Because the arithmetic path is shared conceptually with `fmadd.c` but the output packing differs, result-rounding drift between the two files is the main risk.

## Test/Build Signals
Compiled only with full emulation.
