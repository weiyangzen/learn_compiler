# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/member-on-parent-bounds.yaml

## Purpose

This YAML object test checks the boundary case where a complete member starts exactly at the parent structure's byte-size boundary. It models `Foo` with byte size 4 and `int mem` at offset 4.

## Important APIs/Data Structures

Important data includes a signed `int` base type, a `DW_TAG_structure_type` `Foo` with `DW_AT_byte_size = 0x04`, and a `DW_TAG_member` `mem` whose `DW_AT_data_member_location` is exactly `0x04`. It uses `yaml2obj`, `lldb-test symbols --find=type`, and FileCheck.

## Control Flow

The flow creates the ELF object, asks LLDB to find `Foo`, and checks that one type is found while triggering layout validation on the edge offset. Unlike the incomplete-member case, `mem` has a complete 4-byte type, so its storage would extend past the parent.

## Dependencies

It depends on yaml2obj's DWARF emission, LLDB's structure layout parser, Clang AST type construction, and FileCheck. The test avoids compiler variability by encoding DWARF directly.

## Integration Points

This integrates with the same parser boundary logic as the beyond-bounds and incomplete-member tests. It helps separate legal zero-sized/incomplete-edge cases from complete members that cannot fit inside the parent type.

## Risks

The risk is off-by-one validation: treating offset equal to parent size as always legal would admit complete members outside storage, while treating it as always fatal would reject incomplete or zero-sized patterns in neighboring tests.

## Test and Build Signals

A passing run converts the YAML and produces `Found 1 types:` for `Foo` without a crash. Any expected warning/error text is visible because stderr is redirected into the FileCheck stream.
