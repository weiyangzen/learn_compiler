# Research: sources/llvm-project/clang-tools-extra/clangd/ASTSignals.h

## Purpose
`ASTSignals.h` declares the AST-derived signal bundle clangd computes asynchronously for features that need file-local semantic context.

## Important APIs/data structures
- `ASTSignals::ReferencedSymbols` maps `SymbolID` to occurrence counts.
- `ASTSignals::RelatedNamespaces` maps namespace spellings to counts of distinct referenced symbols.
- `ASTSignals::InsertionDirective` records whether new includes should prefer `#include` or `#import`.
- `ASTSignals::derive()` computes the bundle from a `ParsedAST`.

## Control flow
The header declares a simple value struct with default include directive `Include`. The static derive function is implemented in `ASTSignals.cpp`.

## Dependencies
It depends on `ParsedAST`, clangd index symbol types, and LLVM dense/string maps.

## Integration points
AST workers can publish this struct for completion ranking, include insertion, and other features that need semantic hints after AST computation.

## Risks
The comments explicitly state the data may be stale or absent, so consumers must treat it as advisory.

## Test/build signals
Compilation validates the struct with clangd index and parsed AST APIs. Unit tests should verify the derived counts and directive value through `ASTSignals.cpp`.
