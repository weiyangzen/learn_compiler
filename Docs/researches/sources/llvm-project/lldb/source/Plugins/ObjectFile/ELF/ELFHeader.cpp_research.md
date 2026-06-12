# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/ELF/ELFHeader.cpp

## Purpose
This file implements generic ELF structure parsing helpers for LLDB's ELF object-file reader.

## Important APIs/data structures
Implemented structures include `ELFHeader`, `ELFSectionHeader`, `ELFProgramHeader`, `ELFSymbol`, `ELFDynamic`, `ELFRel`, and `ELFRela`. Utility functions `GetMaxU64` and `GetMaxS64` parse width-dependent integer fields with offset rollback on failure.

## Control flow
`ELFHeader::Parse` reads `e_ident`, configures byte order and address size, parses fixed header fields, initializes actual counts from header values, and reads section-header #0 for extended counts when sentinel values are present. Other `Parse` methods branch on the extractor address size to read 32-bit or 64-bit layouts into generic 64-bit-capable fields.

## Dependencies
The implementation depends on LLVM ELF constants, LLDB `DataExtractor`, `SectionList`, `Stream`, and C string initialization.

## Integration points
`ObjectFileELF.cpp` uses these parsed structures for file identification, section/program header processing, symbol import, dynamic table handling, relocation processing, and architecture-specific jump-slot relocation handling.

## Risks
`GetRelocationJumpSlotType` asserts on unsupported architectures, so callers must avoid requesting it for unknown machines. Header extension parsing silently leaves original sentinel-derived values if section #0 cannot be parsed. Section-index-to-name lookup assumes a non-null section list in the default case.

## Test/build signals
Tests should cover ELF magic/address-size detection, little and big endian parsing, 32-bit versus 64-bit symbol/program/section layouts, extended header counts, jump-slot relocation type mapping, and malformed truncation rollback.
