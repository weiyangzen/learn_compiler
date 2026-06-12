# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/ELF/ELFHeader.h

## Purpose
This header defines LLDB's generic in-memory representations of ELF headers, sections, program headers, symbols, dynamic entries, and relocations.

## Important APIs/data structures
It defines width-neutral ELF typedefs and structs `ELFHeader`, `ELFSectionHeader`, `ELFProgramHeader`, `ELFSymbol`, `ELFDynamic`, `ELFRel`, and `ELFRela`. Important APIs include `ELFHeader::Parse`, `MagicBytesMatch`, `AddressSizeInBytes`, `GetByteOrder`, `HasHeaderExtension`, `GetRelocationJumpSlotType`, per-structure `Parse` methods, and relocation type/symbol extractors.

## Control flow
Consumers parse a file header first, which configures byte order and address size in `DataExtractor`. Subsequent section, program, symbol, dynamic, and relocation parses rely on that extractor state to decode either 32-bit or 64-bit ELF layouts into the generic structures.

## Dependencies
The header depends on LLVM binary-format ELF constants and LLDB byte-order/address/offset types. It forward-declares `DataExtractor`.

## Integration points
These structures form the low-level parsing substrate for the ELF object-file plugin and any code needing direct ELF metadata inside LLDB.

## Risks
The abstractions intentionally do not mirror exact binary layout, so serialization by `sizeof` would be incorrect. Callers must parse in the right order so byte order and address size are configured before dependent structures. Extended header fields require section-header #0 availability.

## Test/build signals
Compilation validates API compatibility with `ObjectFileELF`. Parser tests should exercise both class sizes, endian settings, special section indices, relocation helpers, and dynamic-table entries.
