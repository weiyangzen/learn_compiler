# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-types-debug-names-helper.s

## Purpose

This file is the helper-side split-DWARF fixture for BOLT tests that regenerate DWARF v5 `.debug_names` in the presence of type units. It models `helper.cpp` with a function `foo`, a global `fooint`, a local `Foo2Int`, and a header-defined `Foo2a` type.

## Important APIs/Data Structures

- Text symbol `_Z3foov` implements the helper function.
- Global object `fooint` is emitted in `.bss`.
- `.debug_info.dwo` starts with two `DW_TAG_type_unit` units: one for `Foo2Int` and one for `Foo2a`, each identified by a type signature.
- The DWO compile unit contains `fooint`, `_Z3foov`/`foo`, local variables `fint` and `f`, and declaration DIEs that reference type-unit signatures through `DW_AT_signature`.
- Type units in this variant include `DW_AT_comp_dir` and `DW_AT_dwo_name`, which is important for DWO-name rewrite tests.
- `.debug_names` indexes structure types, subprograms, variables, and base types and includes type-unit references through `DW_IDX_type_unit`.

## Control Flow

The executable code for `foo` returns zero. The richer flow is in debug indexing: the helper DWO contributes a compile unit plus type units for `Foo2Int` and `Foo2a`. BOLT must read those units, rewrite DWO names, preserve type signatures, and emit a combined `.debug_names` table when linked with the main fixture.

## Dependencies

The fixture depends on DWARF v5 split DWARF, `-gpubnames`, `-fdebug-types-section`, string-offset tables, type-unit signatures, and debug-name index entries. It is assembled as `helper.dwo` and linked with the main type-unit fixture.

## Integration Points

This file is used by `dwarf5-df-types-debug-names.test` and `dwarf5-df-types-modify-dwo-name.test`, and it is part of the two-CU debug-names scenario. BOLT uses it to validate foreign type-unit accounting, compile-unit offsets, name-index abbreviations, DWO string-table updates, and output-path rewriting.

## Risks

The risk surface is high around type-unit ownership and indexing. BOLT must not duplicate or drop the shared `Foo2a` type, must correctly associate `Foo2Int` with the helper CU, and must update `DW_AT_dwo_name` in both compile and type units. Incorrect `DW_IDX_type_unit` values can make `.debug_names` point at the wrong type signature.

## Test/Build Signals

Expected signals include `.debug_names` output with two CUs and three foreign TUs when paired with the main file, entries for `_Z3foov`, `foo`, `fooint`, `Foo2Int`, `Foo2a`, `int`, and `char`, and rewritten helper DWO strings such as `helper.dwo.dwo` or output-path-derived names.
