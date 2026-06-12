# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbAstBuilderClang.h

## Purpose
`PdbAstBuilderClang.h` declares the Clang implementation of the NativePDB AST builder. It defines the state and private creation routines needed to map PDB UIDs and CodeView records into Clang declarations and types.

## Important APIs/data structures
`DeclStatus` records the owning UID and whether a declaration has been resolved/completed. `PdbAstBuilderClang` implements all `PdbAstBuilder` methods and adds Clang-specific conversion helpers between `CompilerDecl`, `CompilerType`, `CompilerDeclContext`, `clang::Decl`, `clang::QualType`, and `clang::DeclContext`.

Private methods cover parent context lookup, function/block/variable creation, type construction for pointers/modifiers/arrays/records/enums/functions/simple types, function parameter creation, namespace parsing, all-type/all-function parsing, block-child parsing, and decorated-name/type context reconstruction.

State includes `TypeSystemClang`, `ClangASTImporter`, once flags, UID maps, decl status map, C++ record method map, parsed/known namespace sets, and parent-to-namespace mapping.

## Control flow
The class lazily creates types and declarations on demand, caches them by opaque PDB UID, and marks Clang records as externally stored until completion is requested. Namespace and translation-unit parsing can trigger broader scans through TPI and compiland symbols.

## Dependencies
The header depends on `PdbAstBuilder.h`, Clang AST importer, LLVM dense containers, CodeView record declarations, threading once flags, and many forward-declared Clang declaration/type classes.

## Integration points
It integrates with `SymbolFileNativePDB`, `TypeSystemClang`, `UdtRecordCompleter`, PDB type/symbol indexing, Clang AST import/completion, and LLDB declaration-context lookup APIs.

## Risks
The class owns multiple caches that must stay coherent: UID-to-decl, UID-to-type, decl-to-status, and namespace indexes. Mistakes can lead to duplicate declarations, failed completion, or incorrect parent contexts. The once flags make broad parsing one-way per builder instance.

## Test/build signals
Tests should exercise cache reuse, external type completion, namespace lookup including anonymous namespaces, Clang AST dumping, function/block/variable creation, and repeated requests for the same PDB UID.
