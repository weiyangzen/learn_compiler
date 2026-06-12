# Research: sources/llvm-project/clang-tools-extra/include-cleaner/unittests/FindHeadersTest.cpp

## Purpose
This file tests how include-cleaner chooses candidate headers for a file location or symbol. It covers IWYU private/export pragmas, self-contained header traversal, public/preferred hints, standard-library symbols, ranking, and language-sensitive stdlib mappings.

## Important APIs/data structures
`FindHeadersTest` owns `TestInputs`, `PragmaIncludes`, and a `TestAST`. Helpers call `include_cleaner::findHeaders()` for source locations and return `SmallVector<Hinted<Header>>`; `physicalHeader()` converts fixture paths to `FileEntryRef`. `HeadersForSymbolTest` adds `headersForSymbol()` checks by finding canonical `NamedDecl`s via `RecursiveASTVisitor`.

## Control flow
Each test builds in-memory headers, records pragma metadata through a custom `SyntaxOnlyAction`, and asserts provider sets or ordered header rankings. File-location tests validate private mappings, exporter traversal, non-self-contained fragments, and macro-expanded declarations. Symbol tests traverse the AST to find a declaration, then check ranking by publicness, completeness, canonical/private hints, exporter status, name matching, and standard-library recognition.

## Dependencies
The file uses `AnalysisInternal.h`, `TypesInternal.h`, include-cleaner analysis/types/record APIs, Clang AST visitors, `TestAST`, file/source managers, and `clang::tooling::stdlib` mappings. gmock matchers encode set and order expectations.

## Integration points
It exercises the boundary between `PragmaIncludes`, `findHeaders(SourceLocation)`, `findHeaders(stdlib::Symbol)`, and `headersForSymbol()`. The tests also rely on `Record` pragma parsing from headers supplied through `TestInputs::ExtraFiles`.

## Risks
Header ranking expectations are intentionally detailed and can change if include-cleaner ranking heuristics change. Macro-expanded declarations and standard-library ambiguous symbols are fragile because they depend on Clang source-location behavior and stdlib mapping tables. Existing FIXME comments call out known de-duplication and physical-location reporting gaps.

## Test/build signals
Passing tests signal that header candidates are found and ranked consistently for IWYU private/export patterns, transitive exports, non-self-contained fragments, macro-generated declarations, C vs C++ stdlib macro headers, and `UsingShadowDecl` stdlib cases.
