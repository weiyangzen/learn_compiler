# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-skip-forward-decl.s

## Purpose

This test verifies that BOLT does not assign a `DW_IDX_parent` to a `.debug_names` entry when the apparent parent is only a forward declaration. The scenario uses nested namespaces and type units for `A::B::State::InnerState`, with a manually adjusted type-unit parent relationship noted in the comments.

## Important APIs and Data Structures

- The lit flow assembles, links, runs `llvm-bolt --update-debug-sections`, dumps `.debug_names`, and checks with `POSTCHECK`.
- The important DWARF structures include multiple `DW_TAG_type_unit` contributions, namespaces `A` and `B`, a `DW_TAG_structure_type` `State`, a forward declaration via `DW_AT_declaration` plus `DW_AT_signature`, and a `DW_TAG_class_type` named `InnerState`.
- The expected `.debug_names` output includes entries for `int`, `main`, `InnerState`, `_Z9get_statev`, `get_state`, namespaces `A` and `B`, and `State`.

## Control Flow

The object models a function returning `A::B::State::InnerState` plus `main`. BOLT rebuilds `.debug_names` across two type units and a compile unit. FileCheck asserts that the `InnerState` class-type entry carries `DW_IDX_type_unit` and `DW_IDX_die_offset` but does not carry `DW_IDX_parent`, while other entries such as `State` and namespace `B` do have parent links when their parents are indexable definitions.

## Dependencies

- Requires Linux and x86_64 ELF.
- Depends on DWARF v5 type units, type signatures, `DW_IDX_type_unit`, `DW_IDX_die_offset`, and parent-entry references.
- The test's comments state that the assembly was manually modified to avoid a clang bug where a namespace pointed at the CU DIE instead of the type-unit parent.

## Integration Points

This file targets BOLT's parent-selection logic in accelerator-table generation. It integrates type-unit handling, namespace indexing, forward-declaration filtering, and parent reference emission in a single `.debug_names` table.

## Risks

- Treating forward declarations as parents can create misleading lookup hierarchies and invalid parent references.
- Type-unit and compile-unit entry numbering must remain consistent when several DIEs share the same namespace names.
- The output is strict about entry ordering and offsets, so unrelated changes in name-index layout may require careful updates.

## Test and Build Signals

The pass signal is the `POSTCHECK` dump of `.debug_names`. In particular, `InnerState` must be indexed as `DW_TAG_class_type` with a type-unit reference and no parent field, while `State` remains parented under namespace `B`, and namespace entries preserve their own parent relationships.
