# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-structure-type-decl.s

## Purpose

This test verifies that BOLT does not emit `.debug_names` entries for named `DW_TAG_structure_type` DIEs that are only declarations. The source model contains nested `A::B::State::InnerState`, where `InnerState` appears as a declaration-only structure type in a type unit.

## Important APIs and Data Structures

- The lit commands use `llvm-mc`, `%clang`, `llvm-bolt --update-debug-sections`, two `llvm-dwarfdump` calls, and `FileCheck --check-prefix=POSTCHECK`.
- The key DWARF data structures are a `DW_TAG_type_unit`, namespace DIEs, `DW_TAG_class_type` for `State`, declared constructor subprogram DIEs, pointer/formal-parameter DIEs, and a declaration-only `DW_TAG_structure_type` named `InnerState`.
- The decisive attributes are `DW_AT_name ("InnerState")` and `DW_AT_declaration` on the structure-type DIE.

## Control Flow

The test assembles and links an object representing a C++ program with nested types and constructors. After BOLT updates debug sections, the first dwarfdump confirms the declaration-only structure type remains in debug info. The `.debug_names` dump is then checked to ensure `InnerState` is absent from the name index.

## Dependencies

- Requires Linux, x86_64 ELF, and DWARF v5 tooling.
- Depends on type-unit COMDAT sections and `-fdebug-types-section` style debug metadata.
- Uses `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_line`, `.debug_addr`, `.debug_rnglists`, and accelerator-table output.

## Integration Points

The test covers BOLT's `.debug_names` filtering for declaration-only type DIEs. It is parallel in intent to the enumeration declaration test but exercises `DW_TAG_structure_type`, constructor-related children, and namespace nesting.

## Risks

- A generator that indexes every named type would add `InnerState` and regress the intended behavior.
- Declaration-only nested types can look useful for name lookup, but indexing them can point consumers at incomplete debug records.
- Type-unit remapping and declaration filtering must be applied together; skipping either side can produce a bad table.

## Test and Build Signals

The pass signal is that `POSTCHECK` finds the `DW_TAG_structure_type` declaration for `InnerState` in `.debug_info`, then reaches `Name Index` and does not find `"InnerState"` in `.debug_names`.
