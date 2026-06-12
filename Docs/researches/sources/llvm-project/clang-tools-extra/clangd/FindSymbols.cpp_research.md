# Research: sources/llvm-project/clang-tools-extra/clangd/FindSymbols.cpp

## Purpose
Implements clangd workspace symbol search, document outline generation, symbol-location conversion, and LSP symbol-tag computation.

## Important APIs and Data Structures
Tag helpers classify declarations as deprecated, readonly, static, virtual, abstract, final, declarations, definitions, and access levels. `getWorkspaceSymbols()` uses `FuzzyFindRequest`, `FuzzyMatcher`, quality/relevance signals, and `TopN`. `DocumentOutline` builds nested document symbols from `ParsedAST`, with `SymBuilder` handling children and macro expansion containers. Pragma marks are represented by `PragmaMarkSymbol`.

## Control Flow
Workspace search splits qualified queries, configures index fuzzy-find scope rules, filters approximate scope matches, resolves symbol locations, scores candidates, and returns top-ranked `SymbolInformation`. Document symbol search traverses local top-level declarations, filters implicit/non-main-file declarations, handles templates/friends/macros, converts declarations with `declToSym()`, then merges `#pragma mark` symbols into the tree.

## Dependencies
Uses clangd AST helpers, fuzzy matching, parsed AST, source-code utilities, index APIs, quality scoring, logging, clang declaration/template/index APIs, lexer token ranges, and LLVM containers.

## Integration Points
Direct implementation for LSP workspace and document symbol requests. Reuses index symbol kind conversion and relevance scoring shared with completion/search features.

## Risks
Macro outline synthesis depends on token-buffer expansion data and has edge cases for nested expansions. Selection ranges must be contained in full ranges; the code falls back by adjusting ranges when clang reports awkward locations. Workspace results depend on URI resolution and index quality.

## Test and Build Signals
Tests should cover qualified and unqualified workspace queries, boosted scopes, result limits, scoring order, document symbol nesting, macro-generated declarations, pragma mark grouping, template instantiations/specializations, Objective-C names, and symbol tags.
