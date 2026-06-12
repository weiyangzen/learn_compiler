# Research: sources/linux/lib/crc/s390/crc32be-vx.c

## Purpose
Implements the s390 vector-extension accelerated big-endian CRC32 helper.

## Important APIs/Data Structures
- Defines `crc32_be_vgfm_16(u32 crc, unsigned char const *buf, size_t size)`.
- Contains `constants_CRC_32_BE[]` for vector folding/reduction.
- Uses constant index macros such as `CONST_R1R2`, `CONST_RU_POLY`, and `CONST_CRC_POLY`.

## Control Flow
The function uses s390 vector/galois-field operations to fold 16-byte-aligned input blocks and reduce the vector accumulator into a CRC32 BE result. Dispatch code handles short, unaligned, and tail data around this helper.

## Dependencies
Depends on s390 FPU/vector support, `<asm/fpu.h>`, inline assembly or compiler vector support in the file, and `crc32-vx.h`.

## Integration Points
Called from the macro-generated `crc32_be_arch()` path in `s390/crc32.h`.

## Risks
Constants are specific to big-endian CRC32; using LE constants or reflected assumptions would break only this path. The function expects the dispatch layer to satisfy size/alignment assumptions.

## Test/Build Signals
Build signal is successful s390 VX object compilation. Runtime signal is CRC32 BE KUnit success on vector-extension systems.
