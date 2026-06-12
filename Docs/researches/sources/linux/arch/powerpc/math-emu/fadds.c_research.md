# Research: sources/linux/arch/powerpc/math-emu/fadds.c

## Purpose
Adds two emulated double operands but rounds/packs the result into single-precision format in the destination register image.

## Important APIs/Data Structures
Uses double-precision unpacking and arithmetic macros, then `__FP_PACK_DS` to produce the architected single-precision result encoding inside the FPR slot.

## Control Flow
Control flow mirrors `fadd.c`: unpack, `FP_ADD_D`, pack-as-single, return exceptions.

## Dependencies
Depends on `double.h` and `single.h` together because the operation is computed in double precision but stored as single.

## Integration Points
Dispatched from `math.c` for `FADDS`.

## Risks
The combination of double unpacking with single packing makes rounding behavior the key risk area. Any mismatch in `__FP_PACK_DS` semantics changes visible results.

## Test/Build Signals
Built only for full emulation.
