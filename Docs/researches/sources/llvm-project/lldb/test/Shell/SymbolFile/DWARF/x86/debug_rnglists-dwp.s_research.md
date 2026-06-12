# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_rnglists-dwp.s

## Purpose
This test verifies DWARF v5 range-list resolution from a `.dwp` package. It is the DWP counterpart to loose DWO range-list tests.

## Important APIs/Data Structures
The assembly can emit either the main skeleton object or the DWP package. It uses `.debug_info`, `.debug_addr`, DWO sections, `.debug_rnglists.dwo`, and `.debug_cu_index` tables. The range-list data describes a child block in `rnglists`.

## Control Flow
`llvm-mc --defsym MAIN=0` produces the main object, and a second assembly pass produces `%t.dwp`. LLDB opens the main object, finds packaged split debug info, and runs `image lookup -v -s lookup_rnglists`.

## Dependencies
Depends on `llvm-mc`, LLDB DWP index handling, and FileCheck.

## Integration Points
This integrates `.debug_cu_index` package lookup with DWARF v5 range-list parsing and block-range output.

## Risks
Risks include hash/index row mismatches, wrong packaged section offsets, or falling back to incomplete skeleton data that lacks the lexical block range.

## Test and Build Signals
Passing output shows `rnglists` over `[0x0-0x3)` and a nested block range `[0x1-0x2)`.
