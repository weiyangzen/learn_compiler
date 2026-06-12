# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/QualityTests.cpp

## Purpose
This file tests clangd code-completion quality and relevance signal extraction plus heuristic sanity. It does not assert an exact ranking model broadly; instead it checks that individual signals are populated and that score direction is reasonable for important cases.

## Important APIs/Data Structures
- `SymbolQualitySignals` captures quality dimensions such as deprecated, reserved name, implementation detail, references, and category.
- `SymbolRelevanceSignals` captures relevance dimensions such as forbidden, name match, file/scope proximity, scope, instance member, context words, base class, and fix-it needs.
- `evaluateHeuristics()` computes quality/relevance scores.
- `sortText()` converts scores and optional names into LSP sort keys.
- `ScopeDistance`, `URIDistance`, `FileDistance`/`SourceParams` provide proximity scoring inputs.
- `CodeCompletionResult`, `Symbol`, `TestTU`, `FileIndex`, `indexMainDecls()`, `findDecl()`, and `findSymbol()` provide AST/index-derived inputs.

## Control Flow
Signal extraction tests build small header/main TUs and merge indexed symbols or sema completion results into quality/relevance structures, checking flags and categories. Sanity tests mutate one signal at a time and compare heuristic direction against defaults. Additional tests check scope proximity ordering, sort text ordering, constructor/class treatment, instance member detection from symbols and AST results, constructor/destructor/operator categories, and ranking penalties for completions that need fix-its.

## Dependencies
The test depends on clangd `FileDistance`, `Quality`, `TestFS`, `TestTU`, `index/FileIndex`, Clang declaration and code-completion APIs, LLVM casting, gtest/gmock, and the unittest URI scheme anchor.

## Integration Points
These signals feed clangd completion ranking and sorting. The tests bridge both indexed symbol paths and Sema completion paths, ensuring the two sources populate compatible quality/relevance metadata.

## Risks
- Heuristic tests intentionally avoid full exact-score coverage, so ranking regressions can still require corpus metrics.
- Score direction assertions can still become brittle when model weights change.
- URI/file proximity relies on the unittest URI scheme being linked through the static anchor.
- Some reference counts are faked because `TestTU` does not count them.

## Test/Build Signals
Passing tests indicate completion scoring inputs remain extractable and broadly monotonic in expected directions. Failures usually mean a category/signal extraction regression or an intentional scoring model change that needs expectation review.
