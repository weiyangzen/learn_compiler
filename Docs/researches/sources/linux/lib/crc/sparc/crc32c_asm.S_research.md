# Research: sources/linux/lib/crc/sparc/crc32c_asm.S

## Purpose
Implements the SPARC64 hardware-opcode loop for CRC32C.

## Important APIs/Data Structures
- Provides `crc32c_sparc64`.
- Operates on a CRC pointer, 64-bit data pointer, and length as declared in `sparc/crc32.h`.

## Control Flow
The assembly loads 64-bit words, applies the SPARC CRC32C opcode in a loop, updates the pointed-to CRC, and returns. Prefix and tail processing are handled by the C dispatch header.

## Dependencies
Depends on SPARC assembler opcode/ASI/VIS headers and CPU support for the CRC32C opcode.

## Integration Points
Called only from `crc32c_arch()` after the header verifies feature availability and prepares aligned data.

## Risks
The routine assumes the C side supplies aligned 64-bit data and an appropriate word count. Calling it on unsupported hardware would fault.

## Test/Build Signals
Build signal is successful SPARC assembly and symbol linkage. Runtime signal is CRC32C KUnit success on supported SPARC64 systems.
