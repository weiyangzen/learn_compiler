# Research: sources/gcc/libiberty/dwarfnames.c

## Purpose
Provides string lookup helpers for DWARF constants such as tags, forms, attributes, operations, CFA opcodes, index values, and unit types.

## Important APIs/Data Structures
The exported APIs are generated functions like `get_DW_TAG_name`, `get_DW_FORM_name`, `get_DW_AT_name`, `get_DW_OP_name`, `get_DW_CFA_name`, `get_DW_IDX_name`, and `get_DW_UT_name`. There are no runtime tables; macro expansion from `dwarf2.def` generates switch statements directly.

## Control Flow
Each helper is a simple `switch` over an unsigned integer and returns the matching symbolic name string or `0` for unknown values. Almost all logic is performed by the preprocessor while including `dwarf2.def`.

## Dependencies
Depends on `dwarf2.h` and `dwarf2.def` for the canonical DWARF enumerator set. There are no libiberty allocation or container dependencies.

## Integration Points
Useful for debug info printers, diagnostics, and tooling that wants stable human-readable names for DWARF numeric fields without duplicating mappings.

## Risks
Coverage tracks whatever is present in `dwarf2.def`; if new DWARF constants are added there, this file updates automatically, but unknown vendor or future values still map to `0`. Because everything is macro-generated, readability during debugging is lower than a hand-written table.

## Test/Build Signals
Build success mainly proves that the DWARF definition headers are synchronized. The lack of runtime state makes failures likely to surface as missing names rather than memory bugs.
