# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug_line-relative_path.s

## Purpose
This test verifies that LLDB combines a relative compile-unit name with a compile directory when dumping a line table. It checks path normalization rather than code execution.

## Important APIs/Data Structures
The file hand-builds `.debug_abbrev`, `.debug_info`, and `.debug_line`. The compile unit has `DW_AT_name` set to `w/e/r/t.c`, `DW_AT_comp_dir` set to `q`, and `DW_AT_stmt_list` pointing to the line program.

## Control Flow
`llvm-mc` emits the object. LLDB runs `image dump line-table t.c`; the line table resolver must match the basename and display the joined relative path `q/w/e/r/t.c` with platform-neutral separators.

## Dependencies
Depends on `llvm-mc`, LLDB line-table dumping, and FileCheck regex support for slash/backslash alternatives.

## Integration Points
This integrates DWARF compile-unit path attributes with LLDB's source file matching and line-table presentation.

## Risks
Risks include failing to join relative names with comp-dir, double-normalizing separators, or making basename lookup too strict.

## Test and Build Signals
The expected output includes address `0x0` mapped to `q/w/e/r/t.c:1` using either path separator.
