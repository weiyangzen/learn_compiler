# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-enumeration-type-decl.s

## Purpose

This test verifies that BOLT does not emit a `.debug_names` entry for a named `DW_TAG_enumeration_type` DIE when that DIE is only a declaration. The embedded C++ model has `B::State<int>::InnerState` represented in a DWARF type unit with `DW_AT_declaration`.

## Important APIs and Data Structures

- The lit pipeline assembles, links, runs `llvm-bolt --update-debug-sections`, dumps `.debug_info` and `.debug_names`, and checks with the `POSTCHECK` prefix.
- The important DWARF structures are a `DW_TAG_type_unit`, namespace/class/template DIEs, `DW_TAG_member`, the declaration-only `DW_TAG_enumeration_type`, and the generated name index.
- The decisive attributes are `DW_AT_name ("InnerState")`, `DW_AT_byte_size`, and `DW_AT_declaration` on the enumeration DIE.

## Control Flow

The test starts from hand-authored assembly generated from a small C++ template example. After BOLT rewrites the debug sections, `llvm-dwarfdump --show-form --verbose --debug-info` confirms that the enum declaration still exists. The appended `.debug_names` dump is then checked with `POSTCHECK-NOT: "InnerState"`, asserting that declaration-only enum types are skipped during name-index generation.

## Dependencies

- Requires Linux and x86_64 ELF tooling.
- Depends on DWARF v5 type units, string-offset tables, and `.debug_names` generation.
- Uses `-fdebug-types-section` style input and `-gpubnames`-style accelerator-table expectations from the original source comments.

## Integration Points

The test targets BOLT's decision logic for which DIEs are indexable in `.debug_names`. It intersects with type-unit handling because the declaration-only enum lives in a `.debug_info` COMDAT type unit rather than only in the main compile unit.

## Risks

- Indexing declaration-only enum DIEs can expose incomplete types in lookup tables and conflict with consumers expecting definitions.
- Type-unit entries require separate indexing rules from compile-unit entries; regressions may appear only with `DW_TAG_type_unit`.
- A broad change that indexes all named DIEs would fail this test by adding `InnerState`.

## Test and Build Signals

The pass signal is that post-BOLT debug info still shows the `DW_TAG_enumeration_type` declaration with name `InnerState`, but the `.debug_names` section does not contain that string. The test also confirms BOLT can process the type unit without warnings surfaced through the FileCheck path.
