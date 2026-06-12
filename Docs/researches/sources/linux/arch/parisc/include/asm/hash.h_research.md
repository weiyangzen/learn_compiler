# Research: sources/linux/arch/parisc/include/asm/hash.h

## Purpose
Architecture header that defines PARISC hash algorithm helpers and PARISC-specific hashing primitives.

## Important APIs/Data Structures
Defined inline/local routines: `__hash_32`, `hash_64`. Important macros/constants: `HAVE_ARCH__HASH_32`, `HAVE_ARCH_HASH_64`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
