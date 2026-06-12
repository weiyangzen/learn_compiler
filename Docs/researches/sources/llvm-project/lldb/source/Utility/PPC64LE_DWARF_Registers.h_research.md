# Research: sources/llvm-project/lldb/source/Utility/PPC64LE_DWARF_Registers.h

## Purpose
`PPC64LE_DWARF_Registers.h` defines PowerPC 64-bit little-endian DWARF register-number constants for LLDB.

## Important APIs/data structures
The important data structure is an anonymous enum inside `lldb_private::ppc64le_dwarf`. It lists DWARF numbers for general-purpose registers, floating-point registers, vector registers, condition/control registers, and related architecture-specific registers.

## Control flow
This header has no runtime control flow. Consumers include it and reference constants during register mapping and unwind interpretation.

## Dependencies
The header depends on `lldb/lldb-private.h` and include guards.

## Integration points
PowerPC64 little-endian register contexts, DWARF unwind code, expression evaluators, and target ABI logic use these constants to translate between DWARF register numbers and LLDB register definitions.

## Risks
The numbering must match the PPC64LE ABI/DWARF convention. Confusion with big-endian PPC64 mappings can break unwinding or register reads. Register-table updates must be kept in sync with this enum.

## Test/build signals
Compile coverage of PPC64LE support validates header availability. Runtime tests should load PPC64LE debug info and validate unwind/register-number mappings.
