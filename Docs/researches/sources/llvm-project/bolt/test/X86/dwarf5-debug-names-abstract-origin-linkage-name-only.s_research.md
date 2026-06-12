# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-abstract-origin-linkage-name-only.s

## Purpose

This test verifies that BOLT generates a DWARF5 `.debug_names` index for an inlined subroutine whose `DW_AT_abstract_origin` points to a subprogram DIE that has only `DW_AT_linkage_name` and no `DW_AT_name`.

## Important APIs/Data Structures

- `DW_TAG_inlined_subroutine` uses `DW_AT_abstract_origin [DW_FORM_ref4]`.
- The abstract `DW_TAG_subprogram` abbreviation is manually modified to omit `DW_AT_name` and retain `DW_AT_linkage_name`.
- `.debug_names` entries use `DW_IDX_die_offset` and `DW_IDX_parent`.
- BOLT-generated debug names use augmentation string `BOLT`.

## Control Flow

The input represents `foo(int)` inlined into `main`, with DWARF manually edited so the abstract origin can only provide a linkage name. The RUN sequence assembles, links, runs BOLT with debug-section updates, dumps `.debug_names`, and checks the complete generated name index structure. The expected output includes entries for base types, `main`, `_Z3fooi`, and an inlined-subroutine entry for `_Z3fooi` parented under `main`.

## Dependencies

The test depends on DWARF5 `.debug_names`, indexed strings, address tables, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file integrates with BOLT's name-index generation and abstract-origin name resolution. It ensures linkage-name-only abstract subprograms still contribute searchable names and that inlined subroutines get the correct parent relationship.

## Risks

Name resolution through abstract-origin chains can drop entries if code assumes `DW_AT_name` is always present. The FileCheck block is detailed and therefore sensitive to bucket counts, hash values, abbreviation ordering, and exact debug-names formatting.

## Test/Build Signals

The BOLT-generated name index must report one CU, four names, BOLT augmentation, abbreviations for base type, subprogram, and inlined subroutine, and an `_Z3fooi` name with both a subprogram entry and an inlined-subroutine entry parented to the `main` entry.
