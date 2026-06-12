# Research: sources/linux/lib/xz/xz_crc32.c

## Purpose
`xz_crc32.c` implements a compact CRC32 routine for XZ decoding environments that need an internal CRC table rather than the normal kernel CRC32 wrapper.

## Important APIs and Data Structures
- `xz_crc32_table[256]` stores the generated IEEE CRC32 lookup table.
- `xz_crc32_init()` fills the table using polynomial `0xEDB88320`.
- `xz_crc32(buf, size, crc)` updates and returns the complemented CRC value.
- `STATIC_RW_DATA` allows the table storage class to be overridden in pre-boot builds.

## Control Flow
Initialization iterates through all 256 byte values and folds each through eight polynomial steps to populate the table. Runtime CRC updates complement the starting CRC, process each byte by indexing the table with the low byte of `crc` XOR input byte, shift the CRC, and return the final complement.

## Dependencies
The file includes `xz_private.h`, which supplies integer types, size types, and environment-specific definitions. In normal kernel builds, `xz_stream.h` may instead map `xz_crc32()` to the kernel `crc32_le()` implementation when internal CRC32 is not requested.

## Integration Points
The XZ stream decoder uses CRC32 to validate stream headers, block checks, index hashes, and stream footers. Pre-boot decompression paths can use this compact implementation when the full kernel CRC32 implementation is unavailable.

## Risks
- Callers must ensure `xz_crc32_init()` has run before using this table-based implementation.
- This is compact rather than fastest; performance-sensitive normal kernel paths may prefer the mapped kernel CRC32 implementation.
- Any polynomial or complement convention change would break XZ format validation.

## Test/Build Signals
- Tests should verify known CRC32 vectors, incremental update equivalence, zero-length input, and XZ header/footer CRC validation.
- Build should cover configurations that use the internal table and configurations where `xz_stream.h` maps to kernel `crc32_le()`.
