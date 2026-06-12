# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_rnglists-dwo.s

## Purpose
This split-DWARF test verifies DWARF v5 `.debug_rnglists.dwo` handling in a loose DWO-style object. It focuses on block ranges for function `rnglists`.

## Important APIs/Data Structures
The object contains skeleton `.debug_info`, `.debug_addr`, `.debug_rnglists`, and DWO sections `.debug_info.dwo`, `.debug_abbrev.dwo`, and `.debug_rnglists.dwo`. The DWO unit encodes a lexical block range via DWARF v5 range-list entries.

## Control Flow
The test assembles in a temporary directory and runs LLDB on `debug_rnglists-dwo.o`. `image lookup -v -s lookup_rnglists` must load the split debug data and print the function and its child block range.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and split-DWARF lookup in the current directory.

## Integration Points
This integrates DWO unit loading, `.debug_addr`, `.debug_rnglists.dwo`, and LLDB's block range presentation.

## Risks
Risks include not finding DWO data, using the wrong base address for DWO range entries, or producing compile-unit-local IDs that do not distinguish split units.

## Test and Build Signals
Expected output includes `rnglists` over `[0x0-0x3)` and a child block range `[0x1-0x2)`.
