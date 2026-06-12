# Research: sources/llvm-project/bolt/test/X86/dwarf4-sibling.s

## Purpose

This test verifies that BOLT preserves and rewrites DWARF4 `DW_AT_sibling` references correctly during debug-section updates.

## Important APIs/Data Structures

- `DW_AT_sibling [DW_FORM_ref4]` is manually added to a `DW_TAG_structure_type` abbreviation and DIE.
- `DW_TAG_typedef` is placed at the sibling target and refers back to the structure type through `DW_AT_type [DW_FORM_ref4]`.
- `DW_TAG_member` children model the structure members after the sibling target.
- `llvm-bolt --update-debug-sections` rewrites the debug information, and `llvm-dwarfdump --debug-info` exposes the final DIE references.

## Control Flow

The test builds a simple `main` using a typedef'd anonymous structure. Its DWARF is manually modified so the structure DIE carries a sibling reference to the typedef DIE, and the typedef type reference points back to the structure. The RUN sequence assembles, links, runs BOLT, then checks the bolted debug dump for a structure with `DW_AT_sibling` resolving to the typedef offset and a following typedef whose `DW_AT_type` resolves to the structure.

## Dependencies

The test depends on Linux, DWARF4 `DW_FORM_ref4` semantics, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file targets BOLT's DIE traversal and reference-update logic. `DW_AT_sibling` can affect how consumers skip children, so the test ensures BOLT can preserve sibling edges while maintaining valid local type references.

## Risks

Sibling references are offset-sensitive. Any manual DIE layout change can invalidate the expected offsets or alter traversal behavior. A bug in BOLT's child iteration could skip member DIEs or corrupt the typedef's back-reference while still leaving superficial structure output intact.

## Test/Build Signals

The post-BOLT `llvm-dwarfdump` must show DWARF4 output where `DW_TAG_structure_type` has `DW_AT_sibling [DW_FORM_ref4]` resolving to `cu + 0x0062`, followed by a `DW_TAG_typedef` whose `DW_AT_type [DW_FORM_ref4]` resolves to the structure at `cu + 0x0059`.
