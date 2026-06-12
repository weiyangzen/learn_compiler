# Research: sources/linux/arch/powerpc/math-emu/fsqrts.c

## Purpose
Single-result square-root helper that performs the sqrt in software and packs the architectural single-precision result.

## Important APIs/Data Structures
Uses the same invalid checks and `FP_SQRT_D` operation as `fsqrt.c`, followed by `__FP_PACK_DS`.

## Control Flow
The helper unpacks the source double, flags invalid special cases, computes the square root, packs the single-result encoding, and returns exception bits.

## Dependencies
Depends on `double.h`, `single.h`, and `soft-fp`.

## Integration Points
Dispatched by `math.c` for `FSQRTS`.

## Risks
The same special-case policy risks apply as in `fsqrt.c`, plus the added sensitivity of single-result rounding.

## Test/Build Signals
Built in the common math-emulation object list.
