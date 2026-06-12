# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/member-beyond-parent-bounds.yaml

## Purpose

This YAML object test checks LLDB diagnostics for a complete structure member whose offset is larger than the parent structure size. It models `Foo` with byte size 4 and `int mem` at offset 5, which is beyond the valid parent bounds.

## Important APIs/Data Structures

The DWARF model contains a compile unit, signed `int` base type, `DW_TAG_structure_type` `Foo` with `DW_AT_byte_size = 0x04`, and a `DW_TAG_member` `mem` with `DW_AT_data_member_location = 0x05`. The harness uses `yaml2obj`, `lldb-test symbols --name=Foo --find=type`, stderr capture, and FileCheck.

## Control Flow

The test converts YAML to an object and asks LLDB to materialize `Foo`. It expects the type lookup path to complete and find one type while exercising validation for a member located beyond the containing type.

## Dependencies

It depends on yaml2obj, LLDB DWARF parsing, Clang AST layout construction, and FileCheck. No compiler is involved because the invalid layout is hand-authored in DWARF YAML.

## Integration Points

This integrates with `DWARFASTParserClang` member layout validation and with LLDB's user-visible type lookup diagnostics. It should be interpreted together with `member-on-parent-bounds.yaml` and `incomplete-member-beyond-parent-bounds.yaml`.

## Risks

The risk is either accepting a complete out-of-bounds member too quietly or failing the entire type lookup. The intended behavior is robust parsing and diagnostics without crashing or dropping the containing type.

## Test and Build Signals

Passing signals are successful object generation and `lldb-test` output containing `Found 1 types:` for `Foo`. Capturing `2>&1` means diagnostic text can also be checked by FileCheck if the expected pattern includes it.
