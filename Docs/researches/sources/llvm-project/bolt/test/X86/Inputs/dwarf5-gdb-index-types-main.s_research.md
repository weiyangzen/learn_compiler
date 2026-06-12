# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-gdb-index-types-main.s

## Purpose
This main input is the companion DWARF v5 file for testing GDB index generation with type units. It defines `main`, emits a type unit for struct-like type `S`, and includes GNU public name/type sections that should feed index creation.

## Important APIs/Data Structures
The exported function is `main`. Debug data includes a COMDAT `.debug_info` type unit, a normal `.debug_info` compile unit, `.debug_abbrev`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, `.debug_gnu_pubnames`, `.debug_gnu_pubtypes`, and `.debug_line`. It uses `DW_TAG_type_unit`, `DW_TAG_structure_type`, `DW_TAG_member`, `DW_TAG_compile_unit`, `DW_TAG_subprogram`, `DW_TAG_variable`, `DW_TAG_typedef`, and type-signature references.

## Control Flow
`main` is a compact function with a single return path. Debug information first defines the `S` type unit and its members, then the compile unit records `main`, a local variable `s`, a typedef/reference structure, and base types. Public name/type records advertise `main`, `int`, `S`, and `unsigned int`.

## Dependencies
The file depends on DWARF v5 indexed strings and addresses, COMDAT type-unit sections, and GNU pubnames/pubtypes. It is intended to be used with the helper GDB-index type file, which provides `foo` and `S2`.

## Integration Points
The key integration point is the debug index pipeline. After BOLT rewriting, index construction should still see the `main` public name and the public types from the type unit and compile unit. The `.debug_addr` base must remain aligned with low/high PC attributes for `main`.

## Risks
Risks include excluding type-unit DIEs from index data, mishandling `DW_AT_signature`, corrupting string-offset bases, or accidentally merging `S` with helper-side `S2`. A small function body also makes low/high PC updates easy to get wrong if address indexes are reordered.

## Test/Build Signals
No inline test directives are present. Good signals are successful assembly, `.debug_info` version 5 type and compile units, `.debug_gnu_pubnames` entry for `main`, `.debug_gnu_pubtypes` entries for `int`, `S`, and `unsigned int`, and a valid `.debug_addr` table after any rewrite.
