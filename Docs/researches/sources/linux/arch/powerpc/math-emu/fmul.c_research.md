# Research: sources/linux/arch/powerpc/math-emu/fmul.c

## Purpose
Multiplies two emulated doubles and raises the invalid-operation flag for the `inf * 0` and `0 * inf` cases before performing the multiply.

## Important APIs/Data Structures
Uses the standard soft-fp double unpack/multiply/pack APIs plus class checks against `FP_CLS_INF` and `FP_CLS_ZERO`.

## Control Flow
The helper unpacks A and B, sets `EFLAG_VXIMZ` when the multiplicands are infinity and zero in either order, runs `FP_MUL_D`, packs the double result, and returns accumulated exceptions.

## Dependencies
Depends on `asm/sfp-machine.h`, `soft-fp`, and `double.h`.

## Integration Points
Selected by the dispatcher for `FMUL`.

## Risks
Correctness depends on both the explicit invalid-case detection and the soft-fp multiply itself. Because the invalid flag is added manually, accidental refactors can easily remove architectural edge behavior.

## Test/Build Signals
Normal full-emulation build path only.
