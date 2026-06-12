# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwp-debug-types.s

## Purpose
This test verifies LLDB type lookup and variable printing for debug types stored in a DWP package. It covers both direct `type lookup ENUM0` and `target variable A`.

## Important APIs/Data Structures
The main and DWP variants include `.debug_info`, `.debug_abbrev`, `.debug_addr`, `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_types.dwo`, `.debug_cu_index`, and `.debug_tu_index`. Types `ENUM0` and `ENUM1` are represented as packaged type units.

## Control Flow
`llvm-mc --defsym MAIN=0` creates the main object, and `--defsym DWP=0` creates `%t.dwp`. LLDB performs type lookup and variable printing; `lldb-test symbols` also dumps globals/statics and types for structural validation.

## Dependencies
Depends on `llvm-mc`, LLDB, `lldb-test`, FileCheck, and DWP type-unit support.

## Integration Points
This integrates DWP CU/TU indexes, `.debug_types.dwo`, type lookup, enum value printing, and symbol dump reporting.

## Risks
Risks include loading compile units but not type units, confusing multiple enum type signatures, or failing to associate variable `A` with packaged enum types.

## Test and Build Signals
Passing signals include `enum ENUM0 { case0 }`, `target variable A` printing `ENUM0` and `ENUM1` cases, and `lldb-test symbols` sections for globals/statics and types.
