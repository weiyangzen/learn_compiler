# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-cross-cu.s

## Purpose

This lit assembly test verifies that `llvm-bolt --update-debug-sections` rebuilds a DWARF v5 `.debug_names` accelerator table with entries for `DW_AT_abstract_origin` references that cross compile-unit boundaries. The embedded program models `main.cpp` and `helper.cpp`, where `foo(int)` is defined in one CU and inlined into `main` in another CU.

## Important APIs and Data Structures

- Lit uses `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.
- The generated object is DWARF v5 and is linked with `-Wl,-q` so BOLT has relocation/debug context.
- The important DWARF data structures are two compile units, `DW_TAG_subprogram` DIEs for `main` and `foo`, a `DW_TAG_inlined_subroutine` DIE, base-type DIEs for `int` and `char`, and the rebuilt `.debug_names` name index.
- The expected name index contains BOLT augmentation, two CU offsets, five names, and abbreviations using `DW_IDX_compile_unit`, `DW_IDX_die_offset`, and `DW_IDX_parent`.

## Control Flow

The test assembles the hand-authored assembly to an object, links it into an executable, runs BOLT with debug-section updating, dumps `.debug_info` and `.debug_names`, and checks the dumped text. The executable contains an out-of-line `_Z3fooi` and a `main` body with inline debug locations from `helper.cpp`. The FileCheck flow confirms that `_Z3fooi` and `foo` each get both the concrete subprogram entry in CU 1 and the inlined-subroutine entry in CU 0, with the inline entry parented to `main`.

## Dependencies

- Requires Linux because the file has `# REQUIRES: system-linux`.
- Depends on x86_64 ELF assembly semantics, clang linking, BOLT, LLVM DWARF dumping, and FileCheck.
- Relies on DWARF v5 sections including `.debug_info`, `.debug_abbrev`, `.debug_line`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_names`.

## Integration Points

This test covers BOLT's debug-info rewriter and accelerator-table generator, specifically the path that resolves abstract-origin names across CUs and emits a valid parent relationship in `.debug_names`. It also integrates with LLVM's DWARF parser through `llvm-dwarfdump --debug-info -r 0 --debug-names`, which must be able to resolve the post-BOLT CU offsets and DIE references.

## Risks

- Cross-CU references can easily be indexed under the wrong CU if DIE offset remapping and CU numbering diverge.
- Parent indexing is sensitive to the generated entry order; the test captures the `main` entry and expects the inline entry's `DW_IDX_parent` to point to it.
- Hash bucket layout and exact name counts can change if accelerator-table generation semantics change, making the check intentionally strict but somewhat brittle.

## Test and Build Signals

The primary pass signal is a successful `FileCheck --check-prefix=CHECK` over the combined dwarfdump output. It verifies a BOLT-generated `.debug_names` header with CU count 2, name count 5, BOLT augmentation, expected abbreviations, entries for `main`, `_Z3fooi`, `foo`, `int`, and `char`, and correct `DW_IDX_compile_unit` and `DW_IDX_parent` values.
