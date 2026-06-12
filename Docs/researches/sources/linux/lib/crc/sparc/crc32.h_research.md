# Research: sources/linux/lib/crc/sparc/crc32.h

## Purpose
Provides SPARC64 CRC32C opcode dispatch while leaving regular CRC32 variants on generic paths.

## Important APIs/Data Structures
- Uses static key `have_crc32c_opcode`.
- Declares `crc32c_sparc64(u32 *crcp, const u64 *data, size_t len)`.
- Overrides `crc32c_arch()`, init hook, and optimization reporting.

## Control Flow
`crc32c_arch()` falls back to generic unless the CRC32C opcode static key is enabled and input has enough aligned 64-bit data. It handles unaligned prefix and tail with the generic helper, calls the assembly routine for the aligned body, and returns the updated CRC. Init checks SPARC hardware capability bits before enabling the key.

## Dependencies
Depends on SPARC pstate/ELF HWCAP definitions, static branches, and `sparc/crc32c_asm.S`.

## Integration Points
Included by `crc32-main.c` for SPARC optimized builds. Only CRC32C is advertised as optimized.

## Risks
The assembly function takes `u64 *data`, so alignment and length splitting in the header are critical. Feature detection must prevent illegal opcode use.

## Test/Build Signals
Build signal is SPARC optimized CRC32 linkage. Runtime signal is CRC32C KUnit success on hardware advertising the CRC32C opcode.
