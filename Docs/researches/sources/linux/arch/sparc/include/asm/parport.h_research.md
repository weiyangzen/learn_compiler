# Research: sources/linux/arch/sparc/include/asm/parport.h

## Purpose
Wrapper selecting SPARC64-specific parport support or the generic parport implementation for non-64-bit builds.

## Important APIs/Data Structures
- Includes `parport_64.h` on SPARC64, otherwise `asm-generic/parport.h`.

## Control Flow
Compile-time dispatch determines whether the architecture needs the EBUS DMA and SuperIO-specific implementation.

## Dependencies
- Depends on target architecture width.

## Integration Points
Parallel-port support enters through this wrapper on SPARC.

## Risks
Minimal locally.

## Test/Build Signals
Build signal is successful parport compilation on both SPARC targets.
