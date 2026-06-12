# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/PdbAstBuilder.h

## Purpose
`PdbAstBuilder.h` declares the abstract interface for building LLDB compiler declarations, declaration contexts, and types from PDB symbols. It decouples NativePDB symbol parsing from the concrete Clang-backed AST implementation.

## Important APIs/data structures
`PdbAstBuilder` is a pure virtual class. It exposes methods to get or create declarations and declaration contexts by `PdbSymUid`, find parent contexts, ensure functions/inlined functions/blocks/variables exist, create PDB types and typedefs, complete types, parse declarations for a context, find namespaces, and dump the AST.

## Control flow
NativePDB code calls `Ensure*` methods while parsing symbols and calls `GetOrCreate*` methods when LLDB asks for compiler-facing declarations or types. Completion and context parsing are lazy, so the concrete builder can defer expensive type and namespace reconstruction until requested.

## Dependencies
The header depends on LLDB `CompilerDecl`, `CompilerDeclContext`, `CompilerType`, `Stream`, `lldb-types`, LLVM `StringRef`, and `PdbSymUid`.

## Integration points
`PdbAstBuilderClang` implements this interface. `SymbolFileNativePDB` can use the abstract interface without hard-wiring all operations to Clang-specific types at call sites.

## Risks
The interface assumes a compiler type system capable of lazy declaration and type completion. Implementations must maintain stable UID-to-declaration mappings or LLDB lookups will become inconsistent.

## Test/build signals
Tests should indirectly validate the interface through NativePDB type lookup, namespace lookup, function/block/variable declaration creation, type completion, and AST dumping.
