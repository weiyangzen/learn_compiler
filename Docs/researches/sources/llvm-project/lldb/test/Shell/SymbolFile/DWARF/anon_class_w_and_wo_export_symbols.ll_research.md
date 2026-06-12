# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/anon_class_w_and_wo_export_symbols.ll

## Purpose
This LLVM IR test verifies LLDB's Clang AST reconstruction for anonymous and unnamed structs, both with and without `DIFlagExportSymbols`.

## Important APIs/Data Structures
The IR defines `%struct.A` containing three nested struct types and global `@a`. Debug metadata includes `DICompositeType` records for `A`, two anonymous nested structs, and one named member `unnamed`, with one nested type carrying `DIFlagExportSymbols`.

## Control Flow
The file has no executable function body of interest. The test compiles IR to an object, dumps LLDB's reconstructed Clang AST, and dumps DWARF to verify export-symbol metadata.

## Dependencies
It is unsupported on Windows. It depends on `%clangxx_host`, `lldb-test symbols -dump-clang-ast`, `llvm-dwarfdump`, and FileCheck.

## Integration Points
It integrates LLVM debug metadata, DWARF emission, LLDB's DWARF-to-Clang type importer, and AST flags for anonymous versus unnamed records.

## Risks
LLVM IR debug metadata syntax and Clang AST dump formatting can change. The test distinguishes subtle cases: anonymous exported fields should be marked `is_anonymous`, while the named `unnamed` member should not.

## Test and Build Signals
The checked signals are AST `DefinitionData` lines showing `is_anonymous` for the first two nested structs and no `is_anonymous` for the named member, plus DWARF output containing and then not containing `DW_AT_export_symbols`.
