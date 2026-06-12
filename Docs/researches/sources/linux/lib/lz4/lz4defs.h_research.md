# Research: sources/linux/lib/lz4/lz4defs.h

## Purpose

This header provides the shared low-level definitions used by the kernel LZ4 compressor, decompressor, and high-compression implementation. It centralizes byte types, architecture feature selection, LZ4 block constants, unaligned memory access helpers, copy primitives, match counting, and directive enums.

## Important APIs and Data Structures

- Basic aliases: `BYTE`, `U16`, `U32`, `S32`, `U64`, and `uptrval`.
- Architecture flags: `LZ4_ARCH64` follows `CONFIG_64BIT`; `LZ4_LITTLE_ENDIAN` follows `__LITTLE_ENDIAN`.
- Format constants: `MINMATCH`, `WILDCOPYLENGTH`, `LASTLITERALS`, `MFLIMIT`, `MATCH_SAFEGUARD_DISTANCE`, `LZ4_SKIPTRIGGER`, `MAX_DISTANCE`, `ML_BITS`, `ML_MASK`, `RUN_BITS`, and `RUN_MASK`.
- Memory helpers: `LZ4_read16`, `LZ4_read32`, `LZ4_read_ARCH`, `LZ4_write16`, `LZ4_write32`, `LZ4_readLE16`, and `LZ4_writeLE16`.
- Copy and match helpers: `LZ4_copy8`, `LZ4_wildCopy`, `LZ4_NbCommonBytes`, and `LZ4_count`.
- Directive enums: `limitedOutput_directive`, `tableType_t`, `dict_directive`, `dictIssue_directive`, `endCondition_directive`, and `earlyEnd_directive`.

## Control Flow

The header is not a standalone control-flow unit, but its inline helpers shape hot paths in the LZ4 C files. Compression and decompression use `LZ4_read*()` and `LZ4_write*()` for endian-safe unaligned access. `LZ4_copy8()` chooses 64-bit or two 32-bit copies based on the build architecture. `LZ4_wildCopy()` repeatedly copies eight bytes until the destination reaches the requested end, allowing controlled over-copy by callers. `LZ4_count()` compares machine words until a difference appears, uses bit scanning to identify the first differing byte, and then finishes with 32-bit, 16-bit, and byte comparisons near the limit.

## Dependencies

The header depends on kernel unaligned access, bit operations, string functions, and `<linux/lz4.h>`. It uses `get_unaligned`, `put_unaligned`, `get_unaligned_le16`, `put_unaligned_le16`, `__ffs`, `__fls`, `BUILD_BUG_ON`, and compiler-provided `__builtin_memcpy` and `__builtin_memmove`.

## Integration Points

`lz4_compress.c`, `lz4_decompress.c`, and `lz4hc_compress.c` include this header directly. Public LZ4 types and constants from `<linux/lz4.h>` are bridged into the private implementation through this file. The directive enums are the internal contract that lets generic inlined engines compile away unused branches for different wrapper APIs.

## Risks

Changes here affect all LZ4 variants. The wild-copy semantics require callers to maintain enough output slack, and weakening those assumptions can create memory corruption. Endianness and bit-scan behavior must remain consistent with how `LZ4_NbCommonBytes()` interprets word differences. `LZ4_memcpy` and `LZ4_memmove` intentionally use compiler builtins for freestanding inlining; replacing them can affect early-boot or decompressor environments. Constants such as `LASTLITERALS`, `MFLIMIT`, and `MATCH_SAFEGUARD_DISTANCE` are part of LZ4 block parsing invariants.

## Test and Build Signals

Build signals include successful compilation of all LZ4 C files on 32-bit, 64-bit, little-endian, and big-endian configurations. Test signals should include match counting across alignment boundaries, short buffers near `MFLIMIT`, architectures without efficient unaligned access, and decompression paths that exercise `LZ4_wildCopy()` close to output limits. Static assertions through `LZ4_STATIC_ASSERT()` provide compile-time checks for selected format invariants.
