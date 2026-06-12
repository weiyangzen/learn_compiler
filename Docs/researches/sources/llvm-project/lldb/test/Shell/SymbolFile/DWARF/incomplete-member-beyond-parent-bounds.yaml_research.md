# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/incomplete-member-beyond-parent-bounds.yaml

## Purpose

This YAML object test verifies LLDB's handling of a structure member whose offset equals the parent type size when the member type is incomplete. It models `Foo` with byte size 4 and member `mem` at offset 4 pointing to an incomplete `Incomplete` structure.

## Important APIs/Data Structures

Important DWARF data includes a `DW_TAG_compile_unit`, an external declaration-only `DW_TAG_structure_type` named `Incomplete`, a `DW_TAG_structure_type` named `Foo` with `DW_AT_byte_size = 0x04`, and a `DW_TAG_member` named `mem` with `DW_AT_data_member_location = 0x04` and `DW_AT_type` referencing `Incomplete`. The test uses `yaml2obj`, `lldb-test symbols --find=type`, and FileCheck.

## Control Flow

The flow materializes the YAML into an ELF object, asks LLDB to find type `Foo`, and checks that one type is found. The important behavior is that LLDB does not reject the member simply because its offset is at the parent boundary when its size is unknown.

## Dependencies

It depends on yaml2obj's DWARF YAML schema, LLDB's DWARF parser and Clang AST importer, and FileCheck. The object is synthetic ELF64 x86_64 debug data, so no source compilation is involved.

## Integration Points

This integrates with `DWARFASTParserClang` layout validation for structure members and with `lldb-test` type rendering. It is adjacent to the bounds tests for complete members at or beyond parent size.

## Risks

The risk is over-eager layout validation: rejecting incomplete members at boundary offsets can hide valid forward-declared or compiler-produced constructs. A weaker parser could also silently accept truly invalid complete-member layouts, so this test should be read with the neighboring complete-member cases.

## Test and Build Signals

Passing signals are successful `yaml2obj` conversion and `lldb-test symbols --name=Foo --find=type` output containing `Found 1 types:` without a fatal parse error.
