# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dir-separator-posix.s

## Purpose
This test validates LLDB's source lookup and breakpoint behavior for POSIX absolute source paths in DWARF line tables. It provides a baseline for separator handling against the Windows variants.

## Important APIs/Data Structures
The file emits `_start`, `.debug_info`, `.debug_abbrev`, `.debug_str`, and `.debug_line` with files `/tmp/a.c` and `/tmp/b.c`.

## Control Flow
`llvm-mc` assembles the object, `ld.lld -z separate-code` links it, and LLDB executes `Inputs/dir-separator-posix.lldbinit`. The commands dump line tables and set breakpoints by basename and absolute path.

## Dependencies
Requires `lld`. Depends on `llvm-mc`, `ld.lld`, LLDB, FileCheck, and the referenced LLDB init script.

## Integration Points
This integrates line-table file entries with LLDB's POSIX source manager and breakpoint resolver.

## Risks
Risks include basename matching regressions, incorrect linked address assumptions under `-z separate-code`, or accidentally normalizing POSIX paths as Windows paths.

## Test and Build Signals
Passing output shows `/tmp/a.c` and `/tmp/b.c` line rows and breakpoints at `_start` and `_start + 1`.
