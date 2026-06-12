# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_line-tombstone.s

## Purpose
This test verifies that LLDB handles tombstone addresses in a DWARF line table without emitting bogus line entries. It keeps a minimal `main` symbol and line program around addresses `0x1000` and `0x1001`.

## Important APIs/Data Structures
Important structures are `.debug_info`, `.debug_abbrev`, and `.debug_line`, with a hand-authored line program containing tombstone-style address records. The API under test is LLDB's line-table lookup and dump formatting.

## Control Flow
`llvm-mc` assembles the object. LLDB first runs `image lookup -n main -v`, then `image dump line-table main.cpp`. The lookup should show the valid range for `main.cpp:1`, and the dumped table should contain only the valid addresses before exiting cleanly.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and DWARF line-table parsing.

## Integration Points
This integrates line-table decoding with function lookup and source-line table dumping.

## Risks
The main risk is accepting tombstone rows as real code addresses, which would pollute lookup results or breakpoint placement. Another risk is terminating the line-table dump incorrectly after malformed rows.

## Test and Build Signals
Passing signals are a `main.cpp:1` line entry for `[0x1000-0x1001)`, dumped rows for `0x1000` and `0x1001`, and no extra entries before `exit`.
