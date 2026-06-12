# Research: sources/linux/lib/crc/mips/crc32.h

## Purpose
Provides MIPS Release 6 CRC32 and CRC32C hardware-instruction acceleration.

## Important APIs/Data Structures
- Defines instruction-emission macros for toolchains with or without named CRC instruction support.
- Uses static key `have_crc32`.
- Overrides `crc32_le_arch()`, `crc32c_arch()`, `crc32_be_arch`, `crc32_mod_init_arch()`, and `crc32_optimizations_arch()`.

## Control Flow
Dispatch functions fall back to generic base helpers until `cpu_have_feature(MIPS_CRC32)` enables the static key. Enabled paths process unaligned little-endian input in native word-size chunks, using 64-bit instructions on 64-bit builds and 32-bit loops otherwise, then handle 16-bit and byte tails. Big-endian CRC32 remains generic.

## Dependencies
Depends on MIPS CPU feature checks, MIPS register/assembler macros, optional `TOOLCHAIN_SUPPORTS_CRC`, unaligned access helpers, and `crc32-main.c` base helpers.

## Integration Points
Included by the generic CRC32 main object for MIPS optimized builds selected by `CONFIG_CRC32_ARCH`.

## Risks
Assembler macro fallbacks must encode the correct instruction words on toolchains without CRC mnemonics. The 32-bit and 64-bit paths must maintain identical CRC semantics despite different chunk sizes.

## Test/Build Signals
Build signals are MIPS builds with and without direct toolchain CRC mnemonic support. Runtime signals are CRC32 LE and CRC32C KUnit success on MIPSr6 CRC-capable CPUs.
