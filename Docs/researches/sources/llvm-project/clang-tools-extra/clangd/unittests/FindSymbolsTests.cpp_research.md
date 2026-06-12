# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FindSymbolsTests.cpp

## Purpose
This file tests clangd's workspace-symbol and document-symbol extraction. It verifies LSP symbol names, kinds, details, ranges, selection ranges, hierarchy, tags, query semantics, ranking, limits, macros, templates, Objective-C constructs, pragma mark groups, and namespace/scope behavior.

## Important APIs/Data Structures
- `getWorkspaceSymbols(Query, Limit, SymbolIndex *, FilePath)`: workspace symbol query API under test.
- `getDocumentSymbols(ParsedAST)`: document symbol extraction API under test.
- `SymbolInformation` and `DocumentSymbol`: LSP-facing symbol result shapes.
- `SymbolKind` and `SymbolTag`: protocol enums checked for classes, functions, macros, abstract/final/visibility/static/readonly/declaration/definition tags, and more.
- `TestTU`, `ParsedAST`, `Annotations`, and `testPath()`: build indexed TUs and mark expected ranges.
- Local matchers `qName`, `withName`, `withKind`, `withDetail`, `symRange`, `symNameRange`, and `children`.

## Control Flow
Workspace-symbol tests build `TestTU` instances with main code and additional headers, then call a local `getSymbols()` wrapper over `getWorkspaceSymbols()`. They check macros, exclusion of parameters/local variables, globals from headers, unnamed structs, type aliases, main-file symbols, namespace-qualified queries, anonymous namespaces, multi-file includes, global namespace query syntax, enums and enum classes, ranking, query limits, and template specializations. Document-symbol tests build ASTs and call `getDocumentSymbols()`, then validate top-level and nested symbol trees for classes, constructors, methods, friends, aliases, variables, namespaces, declarations versus definitions, concepts, extern/export contexts, templates, namespace aliases, anonymous types, headers, enums, macros and macro-generated ranges, function templates without instantiations, using directives, qualifiers, dependent types, Objective-C categories/class extensions, pragma mark grouping/nesting, and detailed symbol tags.

## Dependencies
The file includes `Annotations.h`, `FindSymbols.h`, `TestFS.h`, `TestTU.h`, LLVM `StringRef`, and GTest/GMock. It relies on clangd's test index produced from `TestTU` and on parsed ASTs for document symbols; it does not call the LSP server layer directly.

## Integration Points
The tested APIs back LSP `workspace/symbol` and `textDocument/documentSymbol`. The suite defines expected mapping from Clang declarations and macros to LSP names, containers, details, kinds, ranges, hierarchy, and tags. It also documents query behavior for scope prefixes and fuzzy matching.

## Risks
Symbol extraction is sensitive to Clang AST changes, source-location handling, macro expansion mapping, and protocol enum mapping. Exact ordering matters in ranking and limit tests. Macro-generated symbols are especially fragile because hierarchy is based on primary name locations and nested macro expansion details can be incomplete. Objective-C and pragma mark handling introduce language-mode-specific behavior.

## Test/Build Signals
The `WorkspaceSymbols.*`, `DocumentSymbols.*`, and `DocumentSymbolsTest.*` cases are the key signals. Passing them confirms both indexed workspace queries and AST-derived document symbol trees produce stable LSP-visible results.
