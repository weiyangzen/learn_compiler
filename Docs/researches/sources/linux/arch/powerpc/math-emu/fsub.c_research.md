# Research: sources/linux/arch/powerpc/math-emu/fsub.c

## Purpose
Subtracts one emulated double-precision operand from another using the soft-fp double pipeline.

## Important APIs/Data Structures
Uses the same soft-fp data model as `fadd.c`, but the core operation is `FP_SUB_D` before `__FP_PACK_D`.

## Control Flow
The function unpacks two doubles, runs subtraction, packs the double result, and returns accumulated exception bits.

## Dependencies
Depends on `asm/sfp-machine.h`, `soft-fp`, and `double.h`.

## Integration Points
Dispatched from `math.c` for `FSUB`.

## Risks
Subtraction shares all soft-fp dependency risks and also relies on the dispatcher to mirror Rc/FPSCR side effects.

## Test/Build Signals
Included only in the full emulation object set.
