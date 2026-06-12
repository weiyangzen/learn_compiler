# Research: sources/linux/tools/include/vdso/const.h

## Purpose
This header defines constant-suffix helper macros shared by VDSO-related headers.

## Important APIs/Data Structures
`UL(x)` appends `UL` to a literal for C code and leaves the value unsuffixed for assembly. `ULL(x)` similarly appends `ULL` for C and leaves the value unsuffixed for assembly.

## Control Flow
There is no runtime flow. The preprocessor chooses definitions based on whether `__ASSEMBLY__` is defined.

## Dependencies
The file is self-contained.

## Integration Points
It supports headers such as `vdso/bits.h` and other low-level code shared between C and assembly contexts.

## Risks
The macros are intended for literal tokens; using expressions may not paste as expected. Assembly and C must continue to see compatible numeric values.

## Test/Build Signals
Build signals include compiling both C and assembly users. Preprocessor checks can confirm `UL(1)` and `ULL(1)` expand appropriately in each context.
