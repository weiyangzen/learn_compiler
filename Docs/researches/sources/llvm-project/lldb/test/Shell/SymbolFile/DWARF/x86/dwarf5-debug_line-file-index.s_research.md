# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwarf5-debug_line-file-index.s

## Purpose
This test verifies DWARF v5 line-table file-index handling when multiple rows map to the same file and line. It specifically expects two matches for `hello.c:1`.

## Important APIs/Data Structures
The assembly emits `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, `.debug_addr`, and `.debug_line`. The line table uses DWARF v5 file table conventions where file indexes differ from older DWARF assumptions.

## Control Flow
`llvm-mc` assembles the object. LLDB runs `image lookup -f hello.c -l 1`; the line resolver must interpret v5 file indexes correctly and return both matching code locations.

## Dependencies
Depends on `llvm-mc`, LLDB line-table parser, and FileCheck.

## Integration Points
This integrates DWARF v5 line-table header/file table parsing with source-line lookup.

## Risks
Risks include off-by-one file indexing, ignoring directory/file tables backed by indexed strings, or returning one match instead of two.

## Test and Build Signals
Passing signal is `2 matches found in hello.c:1`.
