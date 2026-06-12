# Research: sources/llvm-project/lldb/unittests/SymbolFile/DWARF/DWARFDebugNamesIndexTest.cpp

## Purpose
This file tests fully qualified type lookup in `DebugNamesDWARFIndex`. It verifies both indexed parent chains via `DW_IDX_parent` and fallback behavior when `.debug_names` only supplies DIE offsets.

## Important APIs/Data Structures
The test uses `DebugNamesDWARFIndex`, `DWARFDeclContext`, `DWARFDeclContext::Entry`, `DWARFDIE`, and `YAMLModuleTester`. The helper `check_num_matches` builds a declaration context and counts callbacks from `GetFullyQualifiedType`. `make_entry` creates class-type context entries.

## Control Flow
Each test constructs synthetic ELF/DWARF YAML containing `debug_str`, `debug_abbrev`, `debug_info`, and `debug_names`. It obtains the module's `SymbolFileDWARF`, casts the index to `DebugNamesDWARFIndex`, then queries nested class contexts in inner-to-outer order. The first test relies on `DW_IDX_parent` records to infer nesting even though the DIEs are intentionally not nested in `.debug_info`; the second uses physically nested DIEs because parent records are absent.

## Dependencies
Dependencies are LLDB's DWARF index plugin, `DWARFDeclContext`, `YAMLModuleTester`, LLVM DWARF constants, gtest, and gmock. The YAML shape depends on LLVM's object YAML DWARF support for `.debug_names`.

## Integration Points
This protects type lookup used by LLDB expression parsing, type completion, and symbol lookup when indexed DWARF v5 debug names are present. It checks that qualified queries can discriminate `1::2::3` from an unrelated global `3`.

## Risks
The tests rely on exact debug-name entry indices and DIE offsets. If `.debug_names` parsing changes, false failures can occur unless fixtures are updated carefully. Missing parent-chain handling would return ambiguous or overbroad type matches.

## Test/Build Signals
The primary signal is exact match counts from `GetFullyQualifiedType`. A failing count indicates either parent-chain resolution broke or fallback DIE-context reconstruction no longer agrees with the test fixture.
