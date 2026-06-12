# Research: sources/linux/arch/powerpc/math-emu/fnmadd.c

## Purpose
Implements the negated multiply-add form by computing the multiply-add result and then flipping the sign of non-NaN outputs.

## Important APIs/Data Structures
Uses unpacked A/B/C/T/R soft-fp doubles plus the same manual invalid checks as `fmadd.c`. The operation-specific behavior is the final `R_s ^= 1` when the result class is not NaN.

## Control Flow
After unpacking and explicit invalid checks, the helper computes `T = A * C`, adds `T + B`, negates the sign bit of the non-NaN result, packs the double output, and returns exception flags.

## Dependencies
Depends on `soft-fp`, `double.h`, and FPSCR flag definitions.

## Integration Points
Hooked up to `FNMADD` in `math.c`.

## Risks
The late sign inversion is easy to miss when comparing with `fmadd.c`; if the NaN guard is removed, payload/sign behavior changes. The helper also duplicates the same explicit invalid logic as the other fused forms.

## Test/Build Signals
Built only for full emulation.
