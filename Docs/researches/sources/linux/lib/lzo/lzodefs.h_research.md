# Research: sources/linux/lib/lzo/lzodefs.h

## Purpose

This header defines the shared constants and architecture-specific helpers for the kernel LZO implementation. It captures the LZO1X instruction format limits, copy primitives, optional count-trailing-zero acceleration flags, and dictionary sizing used by compression and decompression.

## Important APIs and Data Structures

- Versioning: `LZO_VERSION` is `1`, identifying the LZO-RLE-capable bitstream variant.
- Copy helpers: `COPY4` and `COPY8` perform unaligned word copies, with `COPY8` using 64-bit access on x86_64 and arm64 and two 32-bit copies elsewhere.
- Architecture flags: `LZO_USE_CTZ64`, `LZO_USE_CTZ32`, and `LZO_FAST_64BIT_MEMORY_ACCESS` are selected for supported architectures.
- Match limits: `M1_MAX_OFFSET`, `M2_MAX_OFFSET`, `M3_MAX_OFFSET`, `M4_MAX_OFFSET_V0`, `M4_MAX_OFFSET_V1`, min/max lengths for M1 through M4, and marker values for each instruction class.
- RLE limits: `MIN_ZERO_RUN_LENGTH` and `MAX_ZERO_RUN_LENGTH`.
- Dictionary types: `lzo_dict_t`, `D_BITS`, `D_SIZE`, `D_MASK`, and `D_HIGH`.

## Control Flow

The header has no standalone runtime flow. Its macros are expanded in compressor and decompressor hot paths. The compressor uses the dictionary constants to hash 32-bit input sequences and encode M2, M3, M4, and RLE instructions. The decompressor uses the same marker, length, and offset constants to reverse those instructions safely.

## Dependencies

The header assumes kernel unaligned access helpers and fixed-width integer types are available through including C files. It relies on architecture configuration macros such as `CONFIG_X86_64`, `CONFIG_ARM64`, `CONFIG_X86`, `CONFIG_PPC`, `CONFIG_ARM`, `__LINUX_ARM_ARCH__`, `__BIG_ENDIAN`, and `__LITTLE_ENDIAN`.

## Integration Points

`lzo1x_compress.c` and `lzo1x_decompress_safe.c` include this header directly, and `lzo1x_compress_safe.c` inherits it through the included compressor source. The constants define the private format contract between the LZO encoders and decoder in this directory.

## Risks

Changing marker values, length ranges, or maximum offsets changes the compressed bitstream format and can break compatibility with existing compressed data. Endianness configuration must be unambiguous; the header deliberately errors if both big- and little-endian macros are defined. Copy macro changes can affect architectures without efficient unaligned access. The `lzo_dict_t` width and `D_SIZE` determine dictionary memory layout and must remain compatible with `LZO1X_1_MEM_COMPRESS`.

## Test and Build Signals

Build signals include successful compilation on architectures using 64-bit copy, 32-bit CTZ acceleration, and fallback copy paths. Runtime tests should verify normal and RLE compression/decompression compatibility, maximum M2/M3/M4 offset handling, zero-run minimum and maximum lengths, and behavior on big-endian and little-endian builds.
