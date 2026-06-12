# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ReplaceRandomShuffleCheck.cpp

## Purpose
Implements `modernize-replace-random-shuffle`, replacing removed `std::random_shuffle` calls with `std::shuffle`.

## Important APIs/Data Structures
Uses AST matchers for `CallExpr`, `DeclRefExpr`, optional third random-function argument, and `utils::IncludeInserter` for `<random>`.

## Control Flow
The matcher binds two- and three-argument calls whose declaration is `::std::random_shuffle`. `check` skips macro calls. For two arguments it appends a default `std::mt19937(std::random_device()())`; for three arguments it replaces the random function argument with that generator. It rewrites the callee spelling to `shuffle` or `std::shuffle` based on the original source text and adds `<random>`.

## Dependencies
Depends on AST context/matchers, lexer source extraction, preprocessor callback registration, and include insertion.

## Integration Points
Registered as `modernize-replace-random-shuffle`. Option `IncludeStyle` controls include insertion formatting.

## Risks
The replacement random mechanism changes reproducibility and distribution semantics relative to custom random functions. Callee replacement uses source text and can be fragile around unusual qualifications or macros.

## Test/Build Signals
Tests should cover qualified and unqualified calls, two- and three-argument overloads, macros, include insertion, and generated C++11 compatibility.
