# Research: sources/llvm-project/lld/test/ELF/debug-names-missing-parent.s

## Purpose
Tests clang-17 style `.debug_names` where `DW_TAG_subprogram` entries omit `DW_IDX_parent` attributes.

## Important APIs/Data Structures
Generated C++ namespace fixture with `DW_TAG_namespace`, nested `DW_TAG_subprogram`, `.debug_names`, and lld `--debug-names`.

## Control Flow
The source is assembled and linked. `llvm-dwarfdump --debug-info --debug-names` verifies debug info contains namespace `ns` and function `fa`, and the generated name entries omit parent data where appropriate while preserving compile-unit/die offsets.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Covers lld's tolerance for missing parent indexes in producer-generated name indices.

## Risks
Assuming every subprogram entry has a parent field can crash or misparse clang-17 objects.

## Test/Build Signals
Dwarfdump output shows entries for `fa` and `ns` with `DW_IDX_die_offset` and `DW_IDX_compile_unit`, and no required parent field for `fa`.
