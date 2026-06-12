# Research: sources/llvm-project/clang-tools-extra/include-cleaner/unittests/LocateSymbolTest.cpp

## Purpose
This file tests `locateSymbol()`, the include-cleaner operation that maps declarations and macros to symbol locations or standard-library symbols with completeness hints.

## Important APIs/data structures
`LocateExample` wraps annotated source, a `TestAST`, and helper methods for finding canonical declarations, finding macro definitions, producing annotated `SymbolLocation`s, and exposing `LangOptions`. The tests use `SymbolLocation`, `Macro`, `Hinted<SymbolLocation>`, `Hints::CompleteSymbol`, and `tooling::stdlib::Symbol`.

## Control flow
Each test builds a small annotated translation unit. Declaration tests find a named canonical declaration and compare `locateSymbol()` output to all annotated declaration/definition points. Macro tests find the active macro definition through the preprocessor. Hint tests verify completeness ranking for stdlib symbols, macros, forward declarations, definitions, variable declarations, and functions.

## Dependencies
The file depends on include-cleaner internal analysis/types headers, public `Types.h`, Clang declarations, recursive AST visitor, language options, preprocessor, `TestAST`, LLVM annotations, and gtest/gmock.

## Integration points
It validates the source-location layer consumed by header selection and provider analysis. Standard-library recognition connects Clang declarations/macros to `clang::tooling::stdlib::Symbol`, while non-stdlib declarations remain physical source locations.

## Risks
Completeness hints depend on declaration-kind-specific rules and Clang canonical-declaration behavior. Macro tests rely on the preprocessor retaining the final definition after `#undef` and redefine sequences.

## Test/build signals
Passing tests indicate that include-cleaner locates redeclarations, namespace functions, enum declarations, macros, and standard-library symbols correctly, and that completeness hints are assigned consistently for complete definitions versus forward declarations.
