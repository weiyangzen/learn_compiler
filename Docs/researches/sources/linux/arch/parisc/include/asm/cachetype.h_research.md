# Research: sources/linux/arch/parisc/include/asm/cachetype.h

## Purpose
Architecture header that defines PARISC cache capability flags describing the platform cache model.

## Important APIs/Data Structures
Important macros/constants: `cpu_dcache_is_aliasing`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Direct include dependencies: `linux/types.h`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
