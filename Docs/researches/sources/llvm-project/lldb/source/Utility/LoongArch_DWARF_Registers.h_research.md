# Research: sources/llvm-project/lldb/source/Utility/LoongArch_DWARF_Registers.h

## Purpose
`LoongArch_DWARF_Registers.h` defines LLDB's DWARF register-number constants for LoongArch. It provides a shared enumeration used by architecture-specific register contexts and unwind/debug-info translation code.

## Important APIs/data structures
The important data structure is an anonymous enum inside `lldb_private::loongarch_dwarf`. It enumerates general-purpose, floating-point, vector, and architecture-specific register numbers according to the LoongArch DWARF mapping.

## Control flow
This header has no executable control flow. Including code refers to the enum constants when mapping DWARF register numbers to LLDB register definitions or vice versa.

## Dependencies
The header depends on `lldb/lldb-private.h` and standard include guards.

## Integration points
LoongArch register-context plugins, unwind plans, expression evaluation, and DWARF parsers use these constants to interpret debug information consistently.

## Risks
The enum must match the architecture's DWARF register numbering. Any mismatch causes incorrect unwinding, register display, expression evaluation, or saved-register recovery. Header-only constants can drift from plugin register tables if not tested together.

## Test/build signals
Build signals come from compiling LoongArch-aware register code. Behavioral tests should include DWARF unwind/register mapping cases for LoongArch objects and compare expected register numbers.
