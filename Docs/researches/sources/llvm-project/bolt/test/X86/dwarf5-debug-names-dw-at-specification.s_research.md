# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-dw-at-specification.s

## Purpose

This test verifies that BOLT generates `.debug_names` entries for DIEs whose user-visible names are reached through `DW_AT_specification`. The source model is a C++ structure with static data members declared inside `struct A` and defined later as `A::fully_specified` and `A::smem`.

## Important APIs and Data Structures

- The lit pipeline uses `llvm-mc`, `%clang`, `llvm-bolt --update-debug-sections`, `llvm-dwarfdump --debug-info -r 0 --debug-names`, and `FileCheck`.
- The key DIEs are `DW_TAG_variable` definitions with `DW_AT_specification`, a `DW_TAG_structure_type` for `A`, base types for `int`, `char`, and `__ARRAY_SIZE_TYPE__`, array/subrange types, and a `DW_TAG_subprogram` for `main`.
- The rebuilt name index is expected to have one CU, nine names, four abbreviations, and BOLT augmentation.
- Important indexed names include both demangled/simple and linkage-name forms: `fully_specified`, `_ZN1A15fully_specifiedE`, `smem`, `_ZN1A4smemE`, plus `A`, `main`, `int`, `char`, and `__ARRAY_SIZE_TYPE__`.

## Control Flow

The assembly is assembled and linked, BOLT rewrites debug sections, and the post-BOLT `.debug_names` dump is checked. The test's logical flow is that BOLT sees variable definitions whose direct DIE carries `DW_AT_specification` and `DW_AT_linkage_name`, follows the specification DIE to recover the declared member name and type context, and emits accelerator entries for both the declaration-facing and linkage-facing names.

## Dependencies

- Depends on DWARF v5 forms such as `DW_FORM_strx1`, `DW_FORM_addrx`, `DW_FORM_ref4`, `DW_FORM_exprloc`, and `DW_FORM_sec_offset`.
- Depends on C++ mangled names and static-member debug-info patterns.
- Requires the BOLT debug rewriter to preserve enough reference information to resolve specification chains after binary rewriting.

## Integration Points

The file exercises the integration between BOLT's DIE cloning/remapping code and `.debug_names` construction. It is also tied to LLVM's DWARF accelerator-table reader because the check validates the final table through `llvm-dwarfdump`, not by inspecting raw bytes.

## Risks

- If BOLT only indexes the definition DIE's direct attributes, names inherited from `DW_AT_specification` can disappear.
- If specification references are remapped incorrectly, entries can point to stale or wrong DIE offsets.
- The expected bucket count, name count, and offsets are strict, so changes in accelerator-table policy require deliberate test updates.

## Test and Build Signals

The pass signal is the `BOLT` FileCheck prefix matching a one-CU `.debug_names` table with nine entries. It specifically confirms `DW_TAG_variable` entries for the fully specified and array static members, `DW_TAG_structure_type` for `A`, `DW_TAG_subprogram` for `main`, and base-type entries, all with `DW_IDX_die_offset` and parent-not-indexed fields as expected.
