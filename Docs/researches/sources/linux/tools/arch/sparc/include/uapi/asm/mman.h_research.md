# Research: sources/linux/tools/arch/sparc/include/uapi/asm/mman.h

## Purpose
This tools UAPI header supplies SPARC-specific mmap flag values, imports common generic mman constants, and defines `MAP_32BIT` as a compatibility no-op.

## Important APIs/Data Structures
- Defines SPARC `MAP_DENYWRITE`, `MAP_EXECUTABLE`, `MAP_GROWSDOWN`, `MAP_LOCKED`, and `MAP_NORESERVE`.
- Includes `<uapi/asm-generic/mman-common.h>`.
- Defines `MAP_32BIT` as `0`.

## Control Flow
There is no runtime flow. Preprocessing combines architecture-specific and generic constants.

## Dependencies
It depends on generic `mman-common.h`.

## Integration Points
Perf and other tools use this file for SPARC mmap flag decoding and cross-architecture compilation.

## Risks
SPARC mmap flag values differ from several other architectures. `MAP_32BIT` is only a compatibility shim and has no SPARC semantics.

## Test/Build Signals
Successful SPARC tools builds and mmap flag value checks are expected.
