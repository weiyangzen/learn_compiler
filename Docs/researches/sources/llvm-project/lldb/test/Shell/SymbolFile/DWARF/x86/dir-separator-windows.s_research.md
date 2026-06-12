# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dir-separator-windows.s

## Purpose
This test validates LLDB's source lookup and breakpoint behavior for Windows-style source paths encoded in DWARF on an ELF/x86_64 target. It checks separator normalization independent of host platform conventions.

## Important APIs/Data Structures
The assembly defines `_start` and emits `.debug_info`, `.debug_abbrev`, `.debug_str`, and `.debug_line` with `C:	mp.c` and `C:	mp.c` style paths.

## Control Flow
`llvm-mc` assembles the object, `ld.lld` links it, and LLDB executes `Inputs/dir-separator-windows.lldbinit`. The checks validate line-table display and breakpoint setting via basename and `C:/tmp/b.c`.

## Dependencies
Requires `lld`. Depends on `llvm-mc`, `ld.lld`, LLDB source matching, and FileCheck.

## Integration Points
This integrates DWARF path parsing, host-independent separator handling, and breakpoint file matching.

## Risks
Risks include failing to canonicalize backslashes, mishandling drive letters, or treating slash-normalized and backslash paths as different files.

## Test and Build Signals
Passing output shows Windows-style line-table rows and breakpoints resolving to `_start` and `_start + 1`.
