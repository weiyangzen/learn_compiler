# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-types-line-tables.s

## Purpose
This handwritten test verifies how LLDB associates type-unit declarations with line tables. It covers valid shared line tables, missing `DW_AT_stmt_list`, invalid statement-list offsets, and invalid declaration-file indexes.

## Important APIs/Data Structures
The file defines five `.debug_types` units for structures `A` through `E`, a compile unit referencing their signatures, `.debug_abbrev`, `.debug_str`, and `.debug_line`. The important attributes are `DW_AT_stmt_list`, `DW_AT_decl_file`, and `DW_AT_decl_line`.

## Control Flow
`llvm-mc` assembles the object and `lldb-test symbols` dumps type information. FileCheck expects `A` and `B` to resolve to `b.cc:1` and `b.cc:2`, while `C`, `D`, and `E` retain line numbers even when file/line-table data is absent or invalid.

## Dependencies
Depends on `llvm-mc`, `lldb-test`, FileCheck, and LLDB's type-unit line-table resolver.

## Integration Points
This integrates type-unit parsing with declaration location formatting and line-table lookup fallback behavior.

## Risks
Risks are crashes or dropped types when a type unit lacks a usable line table. Another risk is incorrectly reusing a previous valid table for malformed units.

## Test and Build Signals
Passing signals are five type dump entries: `A` and `B` with `decl = b.cc`, and `C`, `D`, `E` with preserved line numbers 3, 4, and 5.
