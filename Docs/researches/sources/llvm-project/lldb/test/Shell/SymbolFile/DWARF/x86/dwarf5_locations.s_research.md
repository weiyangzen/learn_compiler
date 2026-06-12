# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwarf5_locations.s

## Purpose
This test verifies DWARF v5 address-indexed variable locations using `DW_OP_addrx`. It checks that LLDB keeps the address-index operation in the symbol dump.

## Important APIs/Data Structures
The file emits `.debug_str`, `.debug_str_offsets`, `.debug_abbrev`, `.debug_info`, and `.debug_addr`. The key variable is `color`, whose location expression uses `DW_OP_addrx 0x0`.

## Control Flow
`llvm-mc -g -dwarf-version=5` assembles an object, `ld.lld` links it, and `lldb-test symbols` dumps parsed symbols. FileCheck looks for the `color` variable and its `DW_OP_addrx 0x0` location.

## Dependencies
Requires `lld`. Depends on `llvm-mc`, `ld.lld`, `lldb-test`, and FileCheck.

## Integration Points
This integrates DWARF v5 `.debug_addr` handling with LLDB variable location expression storage/display.

## Risks
Risks include eagerly resolving `DW_OP_addrx` incorrectly, losing the address-base association, or printing a different location expression after link.

## Test and Build Signals
Passing signals are `Variable{0x00000011}, name = "color"` and `location = DW_OP_addrx 0x0`.
