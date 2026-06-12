# Research: sources/llvm-project/clang-tools-extra/clangd/XRefs.cpp

## Purpose
`XRefs.cpp` implements clangd cross-reference features: go-to definition/declaration, textual fallback lookup, document links, document highlights, references, implementations, type hierarchy, call hierarchy, symbol details, and non-local reference extraction.

## Important APIs/data structures
It defines the functions declared in `XRefs.h`, including `locateSymbolAt()`, `locateSymbolTextually()`, `findNearbyIdentifier()`, `getDocumentLinks()`, `findDocumentHighlights()`, `findImplementations()`, `findType()`, `findReferences()`, `getSymbolInfo()`, `findRecordTypeAt()`, `typeParents()`, `getTypeHierarchy()`, `superTypes()`, `subTypes()`, `resolveTypeHierarchy()`, `prepareCallHierarchy()`, `incomingCalls()`, `outgoingCalls()`, and `getNonLocalDeclRefs()`. Important internal structures include `ReferenceFinder`, hierarchy conversion helpers, and control-flow highlighters.

## Control flow
Most features convert an LSP position to a source location, build a `SelectionTree`, map selected AST nodes to target declarations or types, and then enrich AST-derived results with index data. References combine main-file AST indexing with cross-file `SymbolIndex` queries, special handling for macros/includes/overrides, limit handling, and optional container lookup. Hierarchy and call APIs convert AST or index symbols to protocol items, then query relation/ref indexes for parents, children, callers, or callees.

## Dependencies
The implementation depends on clangd AST helpers, selection, source-code conversion, protocol types, include-cleaner, headers, quality/merge logic, symbol and ref indexes, symbol location conversion, Clang AST/indexing/lexing APIs, `HeuristicResolver`, syntax tokens, USR generation, and LLVM containers/errors.

## Integration points
This file is the implementation backing LSP features such as definition, declaration, implementation, references, documentHighlight, documentLink, typeHierarchy, callHierarchy, and symbolInfo. It integrates local `ParsedAST` truth with the potentially stale global index.

## Risks
Index results may be stale or absent, while AST results cover only the current main file. Macro, include, dependent-name, constructor-forwarding, override, and ObjC selector cases require special handling and can produce duplicates or incomplete data. URI/location conversion can fail, and hierarchy recursion needs protection for template patterns.

## Test/build signals
Build signals require successful linkage against clang AST, indexing, include-cleaner, and clangd index libraries. Test signals include accurate cross-file references, no duplicate main-file refs, correct macro/include behavior, valid LSP ranges, bounded `HasMore` behavior, and stable type/call hierarchy resolution.
