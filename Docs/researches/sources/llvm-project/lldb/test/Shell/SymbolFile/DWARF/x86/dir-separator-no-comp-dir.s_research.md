# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dir-separator-no-comp-dir.s

## Purpose
This test verifies LLDB path handling for Windows-style absolute file names when no compile directory is present. It is similar to the Windows separator test but specifically removes `DW_AT_comp_dir` from the equation.

## Important APIs/Data Structures
The assembly emits `_start`, `.debug_info`, `.debug_abbrev`, `.debug_str`, and `.debug_line`. File names in the line table are Windows-style paths such as `C:	mp.c` and `C:	mp.c`.

## Control Flow
`llvm-mc` builds an object, `ld.lld` links it, and LLDB executes the Windows path command script. FileCheck validates line-table dumping and breakpoint setting using both basename and slash-normalized absolute path.

## Dependencies
Requires `lld`. Depends on `llvm-mc`, `ld.lld`, LLDB path normalization, and FileCheck.

## Integration Points
This integrates DWARF path parsing with source lookup and breakpoint resolution across path separator conventions.

## Risks
Risks include treating `C:` as a relative POSIX component, requiring a missing comp-dir, or failing to match `C:/tmp/b.c` against `C:	mp.c`.

## Test and Build Signals
Passing signals are line-table rows under `C:	mp.c`/`b.c` and breakpoints at `_start` and `_start + 1`.
