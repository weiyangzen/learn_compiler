# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-cu-no-debug-addr-helper.s

## Purpose
This file is a negative DWARF v5 compile-unit fixture. It defines a used static object `Foo` but was manually modified to remove `DW_AT_addr_base` from the compile unit and `DW_AT_location` from the variable DIE, while still leaving a `.debug_addr` contribution in the object.

## Important APIs/data structures
The symbol-level object is local `_ZL3Foo`, a four-byte common object. The debug data has a compile unit, a variable DIE for `Foo`, a structure type with member `i`, and an `int` base type. The important structure is the mismatch between the present `.debug_addr` section and the absent CU-level `DW_AT_addr_base` and variable location expression.

## Control flow
There is no executable function control flow. The file contributes data and metadata only.

## Dependencies
The fixture depends on assembler support for DWARF v5 sections and object emission for local common symbols. It does not depend on another source file at runtime, but it is designed to be linked into BOLT tests that inspect debug info behavior across compile units.

## Integration points
BOLT's DWARF reader and writer must handle a CU that has no usable address base and no variable location without assuming every CU with `.debug_addr` needs address-table rewriting. This integrates with CU scanning, address-base lookup, and variable location preservation.

## Risks
Restoring the commented-out `DW_AT_addr_base` or `DW_AT_location` would invalidate the scenario. A reader that treats the orphan `.debug_addr` contribution as authoritative could emit incorrect locations or crash when resolving `DW_FORM_addrx`.

## Test/build signals
Expected signals are successful assembly and BOLT processing without errors about missing address base. Debug dumps should continue to show the missing `DW_AT_addr_base` and missing `DW_AT_location` rather than synthesized entries.
