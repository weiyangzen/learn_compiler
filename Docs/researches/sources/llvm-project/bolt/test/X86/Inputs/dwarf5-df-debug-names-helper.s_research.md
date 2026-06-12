# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-debug-names-helper.s

## Purpose
This helper fixture exercises `.debug_names` for a split-DWARF translation unit that primarily defines data and types rather than functions. The source model includes `Foo2Int` with two `int *` members and a global `fint`.

## Important APIs/Data Structures
The exported runtime symbol is `fint`, a 16-byte BSS object. The debug structures include a skeleton unit, a DWO compile unit, string-offset sections, `.debug_addr` with an address-table entry for `fint`, and `.debug_names` with names for `Foo2Int`, `fint`, and `int`. The DWO DIEs include `DW_TAG_variable`, `DW_TAG_structure_type`, `DW_TAG_member`, pointer types, and the `int` base type.

## Control Flow
There is no executable function body in this file. The object flow is data allocation for `fint`, followed by debug sections that describe the helper translation unit and index its public type and variable names.

## Dependencies
The fixture depends on ELF BSS/object symbol emission, DWARF v5 split-DWARF data structures, `.debug_addr`, and `.debug_names` hash/bucket layout. It also relies on the source-level header model shared with the debug-names main fixture for type-name coverage.

## Integration Points
It is intended to link with debug-names main inputs so BOLT sees multiple CUs contributing `.debug_names` records. The `fint` address-table location and `Foo2Int` type entries are integration points for name-index reconstruction and data-symbol debug preservation.

## Risks
Because the `.debug_names` table explicitly encodes bucket indexes, hashes, string pointers, abbreviation codes, and DIE offsets, edits must update all related fields together. The absence of code means tests may depend heavily on BOLT not assuming each CU has text ranges.

## Test/Build Signals
The leading comments show the fixture was generated with split DWARF, DWARF v5, pubnames, and a fixed debug compilation directory. Validation signals are a 16-byte global `fint`, a valid `.debug_addr` entry to that symbol, and `.debug_names` entries that resolve to `Foo2Int`, `fint`, and `int`.
