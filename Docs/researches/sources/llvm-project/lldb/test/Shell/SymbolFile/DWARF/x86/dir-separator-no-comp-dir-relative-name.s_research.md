# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dir-separator-no-comp-dir-relative-name.s

## Purpose
This path-normalization test verifies LLDB behavior when the compile unit has no compilation directory and file names are relative paths. It checks both line-table display and breakpoint setting with normalized separators.

## Important APIs/Data Structures
The file builds `.debug_info`, `.debug_abbrev`, `.debug_str`, and `.debug_line` for `_start`. Line-table file names include relative `foo/a.c` and `foo/b.c` style paths without `DW_AT_comp_dir`.

## Control Flow
`llvm-mc` assembles the object, `ld.lld -z separate-code` links it, and LLDB runs commands from `Inputs/dir-separator-no-comp-dir-relative-name.lldbinit`. The checks cover `image dump line-table a.c` and breakpoints by `a.c` and `foo/b.c`.

## Dependencies
Requires `lld`. Depends on `llvm-mc`, `ld.lld`, LLDB command scripts, and FileCheck.

## Integration Points
This integrates DWARF line-table path storage with LLDB's source-file resolver and breakpoint resolver.

## Risks
Risks include assuming every CU has `comp_dir`, rejecting relative paths during breakpoint lookup, or mishandling slash/backslash equivalence.

## Test and Build Signals
Passing signals are line-table rows for `foo/a.c` and `foo/b.c`, plus breakpoints at `_start` and `_start + 1`.
