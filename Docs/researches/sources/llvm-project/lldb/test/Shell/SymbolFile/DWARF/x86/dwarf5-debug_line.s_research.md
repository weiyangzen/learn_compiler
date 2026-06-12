# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwarf5-debug_line.s

## Purpose
This test validates basic DWARF v5 `.debug_line` support for source info and breakpoint placement. It uses two files and distinct line numbers to expose file-table and line-program decoding errors.

## Important APIs/Data Structures
The file defines symbol `foo` and emits `.debug_abbrev`, `.debug_info`, and `.debug_line`. The line table maps address ranges to `/file0.c:42`, `/file1.c:47`, and another address used for `file0.c:47`.

## Control Flow
`llvm-mc` builds the object. LLDB runs `source info` for `file0.c` and `file1.c`, then sets breakpoints at `file0.c:42` and `file0.c:47`. The second breakpoint must resolve to `foo + 2`.

## Dependencies
Depends on `llvm-mc`, LLDB, FileCheck, and DWARF v5 line-table parsing.

## Integration Points
This integrates source info queries, line-table decoding, and source breakpoint resolution.

## Risks
Risks include wrong file-index base, losing file entries with root directory forms, or breakpoint placement on the wrong address.

## Test and Build Signals
Passing signals include source ranges for `/file0.c:42` and `/file1.c:47`, plus breakpoints at `foo` and `foo + 2`.
