# Research: sources/linux/arch/sparc/include/asm/irqflags.h

## Purpose
Compile-time wrapper selecting the SPARC32 or SPARC64 local-interrupt flag implementation.

## Important APIs/Data Structures
- Includes `irqflags_64.h` or `irqflags_32.h`.
- No local structs or functions.

## Control Flow
Preprocessor dispatch picks the low-level interrupt flag operations for the build target.

## Dependencies
- Depends on `__arch64__`.

## Integration Points
All `local_irq_*()` architecture hooks for SPARC enter through this wrapper.

## Risks
Only wrapper-selection risk exists here; behavioral correctness is in the sub-headers.

## Test/Build Signals
Build signal is successful inclusion from core kernel headers on both SPARC variants.
