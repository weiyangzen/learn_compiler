# Research: sources/llvm-project/clang-tools-extra/clangd/XRefs.h

## Purpose
`XRefs.h` declares clangd's cross-reference feature API over `ParsedAST`, LSP protocol types, and the optional symbol index.

## Important APIs/data structures
`LocatedSymbol`, `ReferencesResult`, reference attribute bits, stream operators, and all xref query functions are declared here. Functions cover symbol location, textual lookup, document links/highlights, implementations, type lookup, references, symbol info, record type lookup, type hierarchy, call hierarchy, and non-local declaration references.

## Control flow
Feature entry points accept a parsed AST and position or protocol item, optionally query a `SymbolIndex`, and return protocol-ready structures. Some functions are exposed primarily for tests, such as `locateSymbolTextually()` and `findNearbyIdentifier()`.

## Dependencies
The header depends on clangd `Protocol`, `SourceCode`, index interfaces, `SymbolID`, paths, Clang AST type traits, syntax token forward declarations, LLVM streams, and standard optional/vector containers.

## Integration points
It is consumed by `ClangdServer` and LSP handlers to implement editor navigation and hierarchy requests. It is also a stable testing surface for low-level xref behavior.

## Risks
Many functions rely on the AST being fresh for the requested file and on the index being available for cross-file or hierarchy data. Returned locations may be partial when the index lacks definitions or relation data.

## Test/build signals
Compilation of server and tests validates the declarations. Behavioral signals include expected `LocatedSymbol` decl/def cases, reference attributes, hierarchy item data, and no crashes when the index argument is null.
