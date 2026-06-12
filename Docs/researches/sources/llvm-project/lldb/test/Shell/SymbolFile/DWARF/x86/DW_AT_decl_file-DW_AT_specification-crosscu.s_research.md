# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_decl_file-DW_AT_specification-crosscu.s

## Purpose
This test checks that a `DW_AT_decl_file` inherited through `DW_AT_specification` from another compile unit is interpreted using the declaration CU's line table, not the referencing CU's line table.

## Important APIs/Data Structures
The assembly defines `main` and two DWARF compile units. A subprogram definition references a declaration DIE through `DW_AT_specification`; the declaration has `DW_AT_decl_file` and `DW_AT_decl_line`.

## Control Flow
`llvm-mc` creates the object, LLDB runs `image lookup -v -n main`, and FileCheck expects the function type declaration to resolve to `filename1:1`.

## Dependencies
It uses x86_64 Linux assembly, LLDB image lookup, DWARF line table parsing, and FileCheck.

## Integration Points
The test targets cross-CU DIE reference handling in SymbolFileDWARF, especially declaration file resolution through the correct `DW_AT_stmt_list`.

## Risks
Cross-CU references can be cached with the wrong compile-unit context. Such a bug would show plausible but incorrect source filenames.

## Test and Build Signals
Success is `FuncType` output with `decl = filename1:1` for `main`.
