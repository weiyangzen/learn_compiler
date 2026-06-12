# Research: sources/linux/arch/arm/boot/compressed/ashldi3.S

## Purpose
This file imports the generic ARM long-long left-shift helper into the decompressor build so EABI helper references can be satisfied without duplicating the implementation locally.

## Important APIs/data structures
- It includes `../../lib/ashldi3.S`, which provides `__aeabi_llsl`.

## Control flow
- No local control flow exists; the file is a thin inclusion wrapper.

## Dependencies
- Depends on the generic ARM library helper file in `arch/arm/lib`.

## Integration points
- Satisfies 64-bit shift helper references from decompressor code or linked support routines.

## Risks
- Very low local risk; changes in the included generic helper would propagate here automatically.

## Test/build signals
- Successful decompressor linkage without missing `__aeabi_llsl` is the main signal.
