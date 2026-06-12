# Research: sources/linux/tools/arch/powerpc/include/uapi/asm/mman.h

## Purpose
This tools UAPI header supplies PowerPC-specific mmap flag values, imports common generic mman constants, and defines `MAP_32BIT` as a perf compatibility no-op.

## Important APIs/Data Structures
- Defines `MAP_DENYWRITE`, `MAP_EXECUTABLE`, `MAP_GROWSDOWN`, `MAP_LOCKED`, and `MAP_NORESERVE` with PowerPC values.
- Includes `<uapi/asm-generic/mman-common.h>`.
- Defines `MAP_32BIT` as `0`.

## Control Flow
There is no runtime flow. Preprocessing combines architecture-specific flags with generic common constants.

## Dependencies
It depends on the generic `mman-common.h` UAPI header.

## Integration Points
Perf and generic tools mmap flag code include this to obtain PowerPC-correct constants.

## Risks
PowerPC-specific flags must be defined before generic consumers use them. `MAP_32BIT` is only a compile-time compatibility shim.

## Test/Build Signals
Successful PowerPC tools builds and mmap flag decoding checks are the expected signals.
