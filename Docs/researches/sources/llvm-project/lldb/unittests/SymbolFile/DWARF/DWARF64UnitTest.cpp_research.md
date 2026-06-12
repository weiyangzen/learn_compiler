# Research: sources/llvm-project/lldb/unittests/SymbolFile/DWARF/DWARF64UnitTest.cpp

## Purpose
This file tests DWARF64 unit parsing in LLDB's DWARF symbol-file plugin. It covers DWARF v4 compile units and DWARF v5 string-offset-table handling in DWARF64 format.

## Important APIs/Data Structures
Key APIs and structures are `YAMLModuleTester`, `SymbolFileDWARF`, `DWARFDebugInfo::GetUnitAtIndex`, `DWARFUnit`, `DWARFFormValue`, `DWARFDebugInfoEntry`, `DWARFDIE`, and `DwarfFormat::DWARF64`. The tests inspect form parameters, unit version, address byte size, producer, language, attributes, and child DIE names.

## Control Flow
`DWARF64DebugInfoAndCU` builds an ELF/DWARF YAML fixture with a DWARF64 v4 compile unit and a child subprogram, then asserts that LLDB reads DWARF64 form parameters, version 4, 8-byte addresses, Clang producer, C++ language, a zero `DW_AT_stmt_list`, and a valid `DW_TAG_subprogram` child. `DWARF5StrTable` builds a big-endian DWARF64 v5 fixture with `DW_FORM_strx1` and `debug_str_offsets`, then validates the string-offset base, compile-unit name `main.c`, and child subprogram names `foo` and `main`.

## Dependencies
The file depends on `Plugins/SymbolFile/DWARF/DWARFDebugInfo.h`, `DWARFUnit.h`, and `TestingSupport/Symbol/YAMLModuleTester`. YAML fixtures are embedded in the source and use LLVM's yaml2obj-style DWARF descriptions.

## Integration Points
These tests connect YAML object generation, `SymbolFileDWARF` unit discovery, DWARF form decoding, and `DWARFDIE` traversal/name resolution. They protect DWARF64 support used by larger debug-info producers and DWARF v5 string table consumers.

## Risks
DWARF64 length and offset encodings differ from DWARF32, so regressions may only show up with large-format units. DWARF v5 `strx` resolution depends on correct `DW_AT_str_offsets_base` interpretation and endian handling. Attribute-index assertions are tied to the exact abbrev order in the YAML fixture.

## Test/Build Signals
Passing tests indicate that DWARF64 compile units are recognized, unit metadata is decoded, child DIE traversal works, and DWARF v5 indexed strings resolve through the DWARF64 string-offset table.
