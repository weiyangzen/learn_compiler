# Research: sources/linux/lib/crc/loongarch/crc32.h

## Purpose
Provides LoongArch hardware-instruction acceleration for CRC32 LE and CRC32C.

## Important APIs/Data Structures
- Defines inline assembly macros `CRC32()` and `CRC32C()` over LoongArch `crc*`/`crcc*` instructions.
- Uses static key `have_crc32`.
- Overrides `crc32_le_arch()`, `crc32c_arch()`, `crc32_be_arch`, `crc32_mod_init_arch()`, and `crc32_optimizations_arch()`.

## Control Flow
The LE and CRC32C dispatchers fall back to base helpers unless `cpu_has_crc32` enabled the static key. When enabled, they process unaligned input as little-endian 64-bit chunks first, then 32-bit, 16-bit, and 8-bit tails using matching hardware CRC instructions. Big-endian CRC32 is not optimized and maps to the base helper.

## Dependencies
Depends on LoongArch CPU feature reporting, static branches, unaligned little-endian accessors, and `crc32-main.c` base helpers.

## Integration Points
Included by `crc32-main.c` when LoongArch CRC32 architecture optimization is enabled by Kconfig and Makefile include-path selection.

## Risks
The inline assembly instruction names and operand constraints must match toolchain expectations. Tail processing relies on bit tests against remaining length, so pointer updates must stay synchronized with consumed chunks.

## Test/Build Signals
Build signal is a LoongArch `CONFIG_CRC32_ARCH` build. Runtime signal is CRC32 LE and CRC32C KUnit success on CPUs reporting CRC32 support.
