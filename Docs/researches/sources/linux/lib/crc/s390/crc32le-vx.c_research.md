# Research: sources/linux/lib/crc/s390/crc32le-vx.c

## Purpose
Implements s390 vector-extension accelerated helpers for reflected CRC32 LE and CRC32C.

## Important APIs/Data Structures
- Provides `crc32_le_vgfm_16()` and `crc32c_le_vgfm_16()`.
- Uses `crc32_le_vgfm_generic()` with per-polynomial constants.
- Defines constant tables `constants_CRC_32_LE[]` and `constants_CRC_32C_LE[]`.

## Control Flow
The shared generic VX function folds aligned 16-byte input using vector operations, applies the selected polynomial constants, and reduces to the final reflected 32-bit CRC. The public LE and CRC32C helpers pass the appropriate constants. Short prefixes and tails are handled in the s390 dispatch header.

## Dependencies
Depends on s390 vector/FPU support, `<asm/fpu.h>`, and declarations from `crc32-vx.h`.

## Integration Points
Called by the generated `crc32_le_arch()` and `crc32c_arch()` functions in `s390/crc32.h`.

## Risks
The two reflected variants share one implementation but require different constants. Vector context and alignment assumptions are enforced outside this file, so dispatch changes can break it.

## Test/Build Signals
Build signal is successful s390 optimized CRC32 object compilation. Runtime signals are CRC32 LE and CRC32C KUnit success on vector-extension systems.
