# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-types-debug-names-main.s

## Purpose
This main fixture exercises DWARF5 `.debug_names` type-unit handling from the executable entry side. It defines `main`, embeds a shared COMDAT type unit for `Foo2a`, and publishes accelerator entries for `main`, `Foo2a`, `int`, and `char`.

## Important APIs/Data Structures
The code API is the ELF `main` symbol. Debug structures include a COMDAT type unit with signature `1175092228111723119`, a normal DWARF5 compile unit, `.debug_names`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `.debug_abbrev`, and `.debug_line`. `.debug_names` includes one CU, one local type unit, four buckets, four names, augmentation string storage, name hashes, and abbreviation records that distinguish direct DIE offsets from type-unit-indexed DIE offsets.

## Control Flow
`main` creates a small frame, handles a local variable related to the type test, and returns. Debug lookup control begins in the accelerator table and branches by entry kind: direct CU entries resolve to compile-unit DIE offsets, while type entries with `DW_IDX_type_unit` resolve through the local type-unit table before applying the DIE offset.

## Dependencies
The file depends on x86-64 ELF, DWARF5 `.debug_names`, COMDAT type-unit grouping, indexed string/address forms, and C++ ABI naming. It is designed to be paired with the helper fixture so BOLT sees the same type signature across more than one object.

## Integration Points
The relevant integration points are BOLT's type-unit preservation, accelerator-table update, and DWARF DIE-offset rewriting. The file gives BOLT a main CU whose `.debug_names` table references both local compile-unit DIEs and a local type unit.

## Risks
The accelerator table is brittle because the header counts, buckets, hashes, string references, abbreviation table size, and entry offsets all need to agree. If the type unit is deduplicated or reordered by a tool, `DW_IDX_type_unit` indexes must still point to the intended entry. String-offset reordering can also make bucket comments misleading and break lookup.

## Test/Build Signals
Expected build signals are successful assembly and a `main` symbol plus `.debug_names`. Expected debug validation is that dumps can resolve the named entries, especially `Foo2a` through the local type unit, before and after the outer BOLT run.
