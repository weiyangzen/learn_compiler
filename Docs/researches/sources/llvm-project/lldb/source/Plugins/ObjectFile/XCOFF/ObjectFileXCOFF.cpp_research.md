# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/XCOFF/ObjectFileXCOFF.cpp

## Purpose
`ObjectFileXCOFF.cpp` implements LLDB's XCOFF object-file reader for AIX-style 32-bit and 64-bit XCOFF binaries. It recognizes magic bytes, creates LLVM XCOFF object files, extracts module specs, creates sections, and populates symbols.

## Important APIs and Data Structures
Important methods are `Initialize`, `Terminate`, `CreateInstance`, `GetModuleSpecifications`, `GetMagicBytes`, `CreateBinary`, `ParseHeader`, `GetAddressByteSize`, `ParseSymtab`, `CreateSections`, `CreateSectionsWithBitness`, `GetArchitecture`, `CalculateType`, and `MapFileDataWritable`. The templated `XCOFF32` and `XCOFF64` traits from the header select section header types and section iterators.

## Control flow
Creation maps file data if needed, checks big-endian XCOFF magic, remaps the full file when necessary, constructs `ObjectFileXCOFF`, creates an LLVM `XCOFFObjectFile`, and validates the header. Module-spec scanning maps XCOFF32 to PPC and XCOFF64 to PPC64 with AIX OS. Symbol parsing iterates LLVM symbols, normalizes leading-dot function names, filters most hidden external symbols except useful code csects and `TOC`, resolves section-relative addresses, maps symbol types, and appends to LLDB's symtab. Section creation selects 32-bit or 64-bit iteration and maps XCOFF flags to LLDB section types and permissions.

## Dependencies
The file depends on LLDB plugin, module, progress, section, file-system, process/target, symbol, logging, range, status, and stream APIs. It uses LLVM XCOFF binary-format constants and `llvm::object::XCOFFObjectFile`.

## Integration points
The plugin registers under `xcoff` and feeds LLDB module specs, sections, symbols, architecture, and type/strata. It integrates with LLVM's XCOFF parser rather than manually decoding all object structures.

## Risks
Memory-backed XCOFF creation returns null. UUID and dependent-module discovery are not implemented. Address class and dump are minimal. Symbol filtering is conservative and may hide useful non-code hidden externals. Section type mapping only recognizes a subset of DWARF section names.

## Test/Build Signals
Tests should cover XCOFF32 and XCOFF64 magic detection, AIX architecture specs, executable/shared-object flag classification, section creation for text/data/bss/DWARF, symbol name normalization, hidden csect filtering, and invalid/corrupt file handling. Build signals include compatibility with LLVM XCOFF APIs.
