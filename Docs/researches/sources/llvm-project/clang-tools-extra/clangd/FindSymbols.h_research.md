# Research: sources/llvm-project/clang-tools-extra/clangd/FindSymbols.h

## Purpose
Declares workspace-symbol and document-symbol queries plus helper APIs for LSP symbol locations and tags.

## Important APIs and Data Structures
`SymbolTags` is a bitmask for LSP `SymbolTag` values. APIs include `indexToLSPLocation()`, `symbolToLocation()`, `getWorkspaceSymbols()`, `getDocumentSymbols()`, `toSymbolTagBitmask()`, `computeSymbolTags()`, and `getSymbolTags()`.

## Control Flow
Workspace symbol search queries an index by fuzzy name and returns `SymbolInformation`. Document symbol search traverses a `ParsedAST` main-file outline and returns nested `DocumentSymbol` entries.

## Dependencies
Uses clangd `Protocol`, indexed `Symbol`, clang `Decl`, `ParsedAST`, and `SymbolIndex` forward declarations.

## Integration Points
Backs LSP `workspace/symbol` and `textDocument/documentSymbol` behavior. Symbol tags feed editor UI modifiers such as deprecated, readonly, static, and access markers.

## Risks
Tag bitmask size assumes all `SymbolTag` enum values fit in 32 bits. URI resolution for index locations can fail without an adequate TU hint path.

## Test and Build Signals
Tests should cover URI conversion, workspace query scope handling, document outline ordering, and tag derivation across C++, Objective-C, and deprecated/access cases.
