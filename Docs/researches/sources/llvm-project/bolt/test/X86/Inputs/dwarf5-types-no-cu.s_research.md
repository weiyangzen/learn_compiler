# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-types-no-cu.s

## Purpose
This assembly is an edge-case DWARF v5 fixture where type units are present but the compile-unit `.debug_info` contribution has been manually removed. It models global variables `f1` and `f2` of structures `Foo1` and `Foo2`, then intentionally leaves only type units plus minimal object data.

## Important APIs/Data Structures
The object data defines globals `f1` and `f2` in `.bss`. The debug data contains two COMDAT `DW_TAG_type_unit` entries: `Foo1`, a three-byte structure of `char` members `a1`, `a2`, and `a3`; and `Foo2`, an eight-byte structure of `int` members `b1` and `b2`. Supporting structures include `.debug_abbrev`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_line`, but no normal compile-unit DIE.

## Control Flow
There is no executable function control flow. The file exists to provide data symbols and type-unit debug metadata. Debug consumers must tolerate type-unit-only `.debug_info` content without assuming a compile unit is present.

## Dependencies
The file depends on x86-64 ELF object layout, DWARF v5 type-unit encoding, and COMDAT grouping. It is based on Clang output with `-gno-pubnames -fdebug-types-section`, then manually edited to remove the CU.

## Integration Points
BOLT's DWARF reader and writer need to handle this input without crashing or fabricating invalid compile-unit relationships. It is especially relevant to code that iterates `.debug_info` and expects CU records before type units.

## Risks
Many debug-processing algorithms assume at least one compile unit. This fixture can expose null-CU assumptions, missing range base handling, or attempts to attach global variables to nonexistent CUs. Manual edits should not reintroduce a CU or the edge case is lost.

## Test/Build Signals
Successful assembly should produce data symbols `f1` and `f2` and `.debug_info` containing only type units. `llvm-dwarfdump --debug-info` should show `Foo1` and `Foo2` type units and no normal compile unit for `helper.cpp`.
