# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwarf5_tu_index_abbrev_offset.s

## Purpose
This test verifies DWP `.debug_tu_index` handling when type units rely on abbreviation offsets. LLDB must find type `t1` from packaged split debug data.

## Important APIs/Data Structures
The assembly conditionally emits a main object and DWP package with `.debug_info`, `.debug_addr`, `.debug_info.dwo`, `.debug_str.dwo`, `.debug_str_offsets.dwo`, `.debug_abbrev.dwo`, `.debug_tu_index`, and `.debug_cu_index`. The key lookup target is struct `t1`.

## Control Flow
`llvm-mc --defsym MAIN=1` creates the skeleton object, a second pass creates `%t.dwp`, and LLDB runs `image lookup -t t1`. Resolving the type requires reading the TU index row and using the correct abbreviation contribution offset.

## Dependencies
Depends on `llvm-mc`, LLDB DWP/TU index support, and FileCheck.

## Integration Points
This integrates packaged type-unit lookup, `.debug_tu_index` interpretation, split DWARF abbreviation sections, and LLDB type lookup.

## Risks
Risks include applying CU-index logic to TU-index entries, ignoring abbrev offsets, or loading the wrong contribution when multiple units share package sections.

## Test and Build Signals
Passing signal is `struct t1` in the type lookup output.
