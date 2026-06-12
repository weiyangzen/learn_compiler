# Research: sources/llvm-project/bolt/test/X86/dwarf5-form-ref-udata.s

## Purpose

This compact test verifies that BOLT preserves `DW_FORM_ref_udata`, a CU-relative ULEB128 DIE reference form that GCC may emit instead of `DW_FORM_ref4`. The target reference is a subprogram `DW_AT_type` pointing to a base type named `int`.

## Important APIs and Data Structures

- Lit uses `llvm-mc`, `%clang`, `llvm-bolt --update-debug-sections`, `FileCheck` on BOLT output, and `llvm-dwarfdump --show-form --verbose --debug-info`.
- The handcrafted `.debug_abbrev` declares a compile unit, a no-child `DW_TAG_subprogram`, and a no-child `DW_TAG_base_type`.
- The subprogram abbreviation encodes `DW_AT_type` as `DW_FORM_ref_udata`.
- The `.debug_info` body emits `.uleb128 .Ltype_int-.Lcu_begin0` for the subprogram's type reference.

## Control Flow

The object is assembled and linked, then BOLT rewrites debug sections. The first check asserts BOLT does not print a warning. The second check validates that post-BOLT dwarfdump still prints the subprogram `DW_AT_type [DW_FORM_ref_udata]` and resolves it to `"int"`.

## Dependencies

- Requires Linux and x86_64 ELF.
- Depends on DWARF v5 compile-unit encoding and `DW_FORM_ref_udata` support in both BOLT and dwarfdump.
- Includes a dummy `.reloc 0, R_X86_64_NONE` to force relocations against `.text`.

## Integration Points

This file targets the low-level form-preservation path in BOLT's DWARF rewriting. It ensures that reference forms are not blindly canonicalized to `DW_FORM_ref4` or rejected when updating address-bearing debug sections.

## Risks

- Mishandling ULEB128 reference sizes can corrupt following DIE bytes.
- Rewriting the form to a fixed-size reference would violate preservation expectations and could change layout-sensitive debug info.
- Failure to resolve the CU-relative reference would cause the final dump to lose the `"int"` type target.

## Test and Build Signals

The pass signal is no `BOLT-WARNING` during rewriting and a post-BOLT debug-info dump containing `DW_AT_type [DW_FORM_ref_udata]` on a `DW_TAG_subprogram`, with the resolved target string `"int"`.
