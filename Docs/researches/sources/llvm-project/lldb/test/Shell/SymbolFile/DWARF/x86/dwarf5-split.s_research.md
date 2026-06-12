# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwarf5-split.s

## Purpose
This test verifies a basic DWARF v5 split-DWARF flow using a packaged `.dwp` file. LLDB must find split debug info and print global `i = 42`.

## Important APIs/Data Structures
The assembly conditionally emits a main skeleton object or DWP package. Sections include `.debug_info`, `.debug_abbrev`, `.debug_addr`, `.debug_str_offsets.dwo`, `.debug_str.dwo`, `.debug_info.dwo`, `.debug_abbrev.dwo`, and `.debug_cu_index`.

## Control Flow
`llvm-mc --defsym MAIN=1` creates the main object, and a second pass creates `%t.dwp`. LLDB opens the main object and runs `target variable i`, which requires DWP discovery and split-unit completion.

## Dependencies
Depends on `llvm-mc`, LLDB DWP support, and FileCheck.

## Integration Points
This integrates skeleton compile units, DWO IDs, `.debug_cu_index`, DWP section lookup, and variable value materialization.

## Risks
Risks include not locating the DWP by conventional name, misreading v5 string/address bases, or showing an incomplete declaration for `i`.

## Test and Build Signals
Passing signal is `(int) i = 42`.
