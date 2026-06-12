# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_loclists-dwo.s

## Purpose
This split-DWARF test verifies LLDB location-list decoding when `.debug_loclists.dwo` lives in a companion DWO file layout represented by sections in the assembled object. It checks variable ranges inside `lookup_loclists`.

## Important APIs/Data Structures
The object includes skeleton `.debug_info`, `.debug_addr`, `.debug_rnglists`, and split sections `.debug_info.dwo`, `.debug_abbrev.dwo`, and `.debug_loclists.dwo`. Variables `x0` and `x1` use DWO location-list entries that map to RAX and RDX over different ranges.

## Control Flow
The test creates a temp directory, assembles `debug_loclists-dwo.o`, and launches LLDB on that object. `image lookup -v -s lookup_loclists` forces LLDB to load the split unit and print variable ranges.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and local DWO discovery conventions in the temporary directory.

## Integration Points
This integrates split-DWARF unit loading, `.debug_addr` bases, `.debug_rnglists`, `.debug_loclists.dwo`, and variable presentation.

## Risks
Risks include failure to associate the skeleton unit with DWO data, wrong list-base arithmetic, or using main-object loclists parsing rules for DWO sections.

## Test and Build Signals
Expected signals are `x0` over `[0x0-0x3)` with `DW_OP_reg0 RAX` and `x1` over `[0x2-0x4)` with `DW_OP_reg1 RDX`.
