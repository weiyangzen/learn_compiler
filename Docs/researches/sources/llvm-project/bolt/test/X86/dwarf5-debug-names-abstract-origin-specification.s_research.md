# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-names-abstract-origin-specification.s

## Purpose

This test checks BOLT's `.debug_names` generation when name and linkage-name resolution must follow a transitive chain involving `DW_AT_abstract_origin` and `DW_AT_specification`.

## Important APIs/Data Structures

- `DW_TAG_inlined_subroutine` points through `DW_AT_abstract_origin`.
- A subprogram in the abstract chain uses `DW_AT_specification` to resolve declaration information.
- `DW_TAG_class_type`, constructor subprograms, base types, and a static `foo` function all contribute expected name-index entries.
- `.debug_names` uses bucketed hashes, abbreviation records, `DW_IDX_die_offset`, and parent references.

## Control Flow

The assembly models a `State` class whose constructor inlines a static `foo(int)`. The debug info is manually modified so an inlined subroutine redirects to a subprogram with `DW_AT_specification`, forcing BOLT to walk beyond a direct abstract-origin target to find names. After BOLT updates debug sections, the test dumps `.debug_names` and checks that entries for `State`, constructor linkage name, `foo`, `_ZL3fooi`, `main`, `int`, and `char` are present with expected parent relationships for inline entries.

## Dependencies

The test depends on DWARF5 `.debug_names`, `DW_AT_specification`, `DW_AT_abstract_origin`, class and subprogram DIEs, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file targets BOLT's recursive DIE name lookup and parent-index assignment for generated debug names. It is especially relevant to C++ debug info where declarations, concrete definitions, specifications, and inlined instances are split across DIEs.

## Risks

Transitive name resolution can produce missing, duplicated, or wrongly parented entries if cycle handling or precedence rules are wrong. The test's detailed bucket and hash expectations are also sensitive to implementation changes in the DWARF name-index generator.

## Test/Build Signals

The expected `.debug_names` output must include abbreviations for subprogram, class type, inlined subroutine, and base type. It must show `State` with class, constructor, and inline entries, `_ZN5StateC2Ev` with constructor and inline entries, plus separate entries for `_ZL3fooi`, `foo`, `main`, `int`, and `char`.
