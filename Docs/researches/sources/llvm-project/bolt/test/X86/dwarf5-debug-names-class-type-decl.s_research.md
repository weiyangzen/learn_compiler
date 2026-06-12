# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-class-type-decl.s

## Purpose

This test verifies that BOLT does not generate a `.debug_names` entry for a `DW_TAG_class_type` declaration DIE that has `DW_AT_name`.

## Important APIs/Data Structures

- A DWARF5 type unit contains nested namespace DIEs and a `DW_TAG_class_type` for `State`.
- `DW_TAG_class_type` abbreviation 7 represents `InnerState` as a declaration with `DW_AT_name` and `DW_AT_declaration`.
- The compile unit uses type signatures, address/range bases, constructor DIEs, and normal variable/subprogram entries.
- `llvm-dwarfdump --debug-info` and `--debug-names` are concatenated for one FileCheck pass.

## Control Flow

The assembly is derived from a C++ namespace/class example with an inner class declaration and constructors. The RUN pipeline assembles, links, runs BOLT, dumps bolted debug info and debug names, then checks that the debug-info dump still contains the `InnerState` declaration DIE while the generated name index does not contain the string `"InnerState"`.

## Dependencies

The test depends on Linux, DWARF5 type units, `.debug_names`, type signatures, C++-style class DIEs, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file integrates with BOLT's debug-names filtering rules. It ensures declaration-only class type DIEs are preserved in debug info but excluded from the accelerator table, avoiding indexes that suggest a complete type definition is available.

## Risks

A name-index generator that indexes all named class declarations could add a false `InnerState` entry. Conversely, over-filtering could drop real complete type entries. Because the check uses `POSTCHECK-NOT`, unrelated future output containing the literal name in the debug-names region could require tighter check scoping.

## Test/Build Signals

The bolted debug-info dump must show a `DW_TAG_type_unit` containing `DW_TAG_class_type [7]` with name `"InnerState"` and `DW_AT_declaration` true. The following `Name Index` output must not contain `"InnerState"`.
