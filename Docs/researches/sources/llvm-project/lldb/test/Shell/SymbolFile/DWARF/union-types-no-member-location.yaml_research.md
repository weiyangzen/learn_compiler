# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/union-types-no-member-location.yaml

## Purpose

This YAML DWARF test verifies that LLDB accepts union members without an explicit `DW_AT_data_member_location`. GCC emits union members this way, and LLDB should treat the location as zero instead of reporting an invalid error.

## Important APIs/Data Structures

The synthetic object contains base types `int` and `__ARRAY_SIZE_TYPE__`, an `int[32]` array type, `DW_TAG_union_type` `UnionType` with byte size 32, and a `DW_TAG_member` `array` whose type is the array but which has no data-member-location attribute. A `DW_TAG_subprogram` `foo` is also present. The harness uses `yaml2obj`, `lldb-test symbols --find=type`, and FileCheck.

## Control Flow

The flow converts YAML to an ELF object, finds type `UnionType`, and checks that LLDB renders one union type with size 32. Absence of an error is the important behavior; the missing member location is intentional and should be interpreted as the union's zero offset.

## Dependencies

It depends on yaml2obj, LLDB's DWARF parser, Clang AST union layout construction, and FileCheck. The test is compiler-independent because the DWARF is encoded directly.

## Integration Points

This integrates with `DWARFASTParserClang` handling of `DW_TAG_union_type` and member layout. It guards compatibility with GCC-style union debug info.

## Risks

The main risk is applying struct/class member-location rules to unions and rejecting valid GCC DWARF. A separate risk is defaulting missing locations for non-union aggregates too broadly, which could mask malformed input.

## Test and Build Signals

Passing signals are successful YAML conversion and `lldb-test` output containing `Found 1 types:` and a rendered `union UnionType` of size 32.
