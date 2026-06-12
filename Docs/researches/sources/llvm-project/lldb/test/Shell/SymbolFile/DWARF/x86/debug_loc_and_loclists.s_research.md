# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_loc_and_loclists.s

## Purpose
This test verifies that LLDB can parse an object containing both legacy `.debug_loc` and DWARF v5 `.debug_loclists` and select the correct location source per compile unit or variable.

## Important APIs/Data Structures
The file defines two functions, `loc` and `loclists`, with variables `x0` and `x1`. It contains both `.debug_loc` and `.debug_loclists`, plus `.debug_abbrev` and `.debug_info` that point variables at the appropriate list encoding.

## Control Flow
`llvm-mc` builds the object. LLDB runs `image lookup -v -s loc` and `image lookup -v -s loclists`. The first lookup must print a variable location using `DW_OP_reg5 RDI`; the second must print one using `DW_OP_reg0 RAX`.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and x86 register naming.

## Integration Points
This integrates mixed-version DWARF location handling with function symbol lookup and variable location formatting.

## Risks
The risk is global state leakage between `.debug_loc` and `.debug_loclists`, especially if a CU base or list offset is interpreted using the wrong section format.

## Test and Build Signals
Passing signals are correct variable outputs under both lookup labels: `x0` from `[0x0-0x1)` in RDI and `x1` from `[0x1-0x2)` in RAX.
