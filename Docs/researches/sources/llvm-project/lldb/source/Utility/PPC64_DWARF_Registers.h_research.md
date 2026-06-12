# Research: sources/llvm-project/lldb/source/Utility/PPC64_DWARF_Registers.h

## Purpose
`PPC64_DWARF_Registers.h` defines PowerPC 64-bit big-endian DWARF register-number constants for LLDB.

## Important APIs/data structures
The important data structure is an anonymous enum inside `lldb_private::ppc64_dwarf`. It enumerates DWARF register numbers for general-purpose, floating-point, vector, condition/control, and other PPC64 registers.

## Control flow
The header has no executable control flow. It provides named constants that consuming register/unwind code uses directly.

## Dependencies
The header depends on `lldb/lldb-private.h` and include guards.

## Integration points
PPC64 big-endian register contexts, ABI plugins, DWARF unwind logic, and debug-info parsers use these constants for stable register-number translation.

## Risks
The file is easy to confuse with `PPC64LE_DWARF_Registers.h`; endian-specific register numbering differences must be intentional and documented by tests. Incorrect constants cause wrong saved-register recovery and expression/register display failures.

## Test/build signals
Build coverage of PPC64 support validates the constants compile. Runtime tests should cover PPC64 big-endian debug-info unwinding and register mapping.
