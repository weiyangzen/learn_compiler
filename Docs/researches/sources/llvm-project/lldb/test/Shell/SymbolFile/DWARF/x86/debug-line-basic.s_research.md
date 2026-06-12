# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-line-basic.s

## Purpose
This assembly test verifies LLDB's basic `.debug_line` parsing, including statement flags, basic-block/prologue/epilogue flags, file switches, and terminal entries at a module boundary.

## Important APIs/Data Structures
The source emits `.loc` directives for `/tmp/b.c` and `/tmp/c.c`, a compile unit named `a.c`, and a linker-script-controlled layout that places code near the end of the module.

## Control Flow
`llvm-mc` assembles the object, `ld.lld` links it with `Inputs/debug-line-basic.script`, LLDB runs `image dump line-table -v a.c`, and FileCheck matches each verbose line-table row.

## Dependencies
It requires `lld`, x86_64 Linux assembly, the companion linker script, LLDB line-table dumping, and FileCheck.

## Integration Points
The test exercises LLDB's DWARF line table parser and address-to-line rendering, especially final end-of-sequence entries that point outside loaded module memory.

## Risks
Line-table output formatting is exact. Linker layout changes can shift expected addresses and invalidate the boundary-condition coverage.

## Test and Build Signals
Success is the ordered verbose line table from `0x201000` through terminal entries for `/tmp/c.c` and `/tmp/b.c`.
