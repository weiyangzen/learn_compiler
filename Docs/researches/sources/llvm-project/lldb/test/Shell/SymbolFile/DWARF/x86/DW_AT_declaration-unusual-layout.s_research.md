# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_declaration-unusual-layout.s

## Purpose
This split-file assembly test verifies that LLDB respects the complete DWARF layout for a class even when an earlier DIE is only a declaration.

## Important APIs/Data Structures
The test defines data symbol `a` and DWARF for a forward declaration of structure `A`, a later complete `A` with byte size and member `i`, and base type `int`.

## Control Flow
`split-file` separates command and assembly sections, `llvm-mc` assembles the object, LLDB runs `target var a -fx`, and FileCheck expects member `i` to print as `0xbaadf00d`.

## Dependencies
It needs `split-file`, x86_64 Linux assembly, LLDB command sourcing, and FileCheck.

## Integration Points
The test covers SymbolFileDWARF type completion and Clang AST layout replacement when a declaration DIE precedes the definition.

## Risks
If LLDB latches onto the declaration and never completes the type, variable display will be incomplete. If it ignores explicit DWARF layout, it may print the wrong member offset.

## Test and Build Signals
Success is `(A) a = (i = 0xbaadf00d)`.
