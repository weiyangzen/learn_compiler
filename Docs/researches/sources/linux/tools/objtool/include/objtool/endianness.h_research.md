# Research: sources/linux/tools/objtool/include/objtool/endianness.h

## Purpose
Provides byte-swapping helpers for reading and writing multi-byte values in target ELF endianness when host and target differ.

## Important APIs/Data Structures
- `need_bswap(GElf_Ehdr *ehdr)` compares host byte order with ELF `EI_DATA`.
- `__bswap_if_needed(ehdr, val)` swaps 2-, 4-, or 8-byte values, otherwise returns the value unchanged.
- `elf.h` wraps this as `bswap_if_needed(elf, val)`.

## Control Flow
Callers pass an ELF header and a multi-byte value. The macro computes whether swapping is needed and dispatches on `sizeof(val)` to the correct byte-swap primitive.

## Dependencies
Includes Linux kernel utility macros and `<endian.h>`. Requires libelf's `GElf_Ehdr` and ELF data encoding constants through transitive includes.

## Integration Points
Used by ELF relocation and data accessors to keep objtool portable across cross-build/cross-endian situations.

## Risks
The macro supports only 2, 4, and 8 byte values; other sizes intentionally trigger `BUILD_BUG()`. Passing expressions with side effects should be avoided because macro evaluation semantics matter.

## Test/Build Signals
Cross-endian object handling is the key validation signal. Native-endian builds should be unaffected, while unsupported value sizes should fail at build time.
