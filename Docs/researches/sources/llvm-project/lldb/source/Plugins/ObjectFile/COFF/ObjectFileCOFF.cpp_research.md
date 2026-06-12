# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/COFF/ObjectFileCOFF.cpp

## Purpose
This file implements LLDB's generic Microsoft-style COFF object-file reader for object files, including architecture discovery, section creation, and symbol table import.

## Important APIs/data structures
Key APIs are `CreateInstance`, `GetModuleSpecifications`, `GetArchitecture`, `CreateSections`, `ParseSymtab`, and `ParseHeader`. It owns an `llvm::object::COFFObjectFile` and uses LLVM `COFFSymbolRef`, `coff_section`, and `createBinary`.

## Control flow
Creation maps file data if needed, converts virtual extractors to contiguous data, verifies COFF magic, remaps the full file when only a prefix was available, and creates an LLVM COFF object. Module-spec discovery maps COFF machine types to Windows MSVC triples. Section creation maps COFF section names/characteristics to LLDB section types and permissions. Symbol parsing converts COFF symbols into LLDB `Symbol` entries with section-relative or absolute addresses.

## Dependencies
The implementation depends on LLVM object and binary-format APIs, LLDB `PluginManager`, `ModuleSpec`, `DataExtractor`, logging, sections, symbols, and module locking.

## Integration points
It registers as the `COFF` object-file plugin. It feeds LLDB symbol tables and section lists from LLVM's COFF parser and provides module specs to higher-level module loading.

## Risks
Only COFF object files are accepted, not PE/COFF executables. Memory-backed creation is unsupported. Section type inference is heuristic for CodeView, DWARF, clang AST, code, data, and zerofill sections. There appears to be a missing explicit `case` label before appending the i686 module spec in `GetModuleSpecifications`, which warrants compiler/test attention.

## Test/build signals
Tests should cover machine-type mapping, sparse extractor safety, section permissions/types, absolute and section-relative symbols, invalid COFF rejection, and unsupported memory creation.
