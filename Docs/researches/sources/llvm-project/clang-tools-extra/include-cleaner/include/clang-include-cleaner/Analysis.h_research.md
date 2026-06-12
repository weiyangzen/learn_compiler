# Research: sources/llvm-project/clang-tools-extra/include-cleaner/include/clang-include-cleaner/Analysis.h

## Purpose
Declares the public include-cleaner analysis API for discovering used symbols, missing includes, unused includes, and applying include fixes.

## Important APIs/data structures
Defines `UsedSymbolCB`, `AnalysisResults`, `walkUsed`, `analyze`, `fixIncludes`, and `headersForSymbol`.

## Control flow
The header describes a pipeline where AST roots and recorded macro references are walked, providers are discovered, includes are classified, and edits can be generated from `AnalysisResults`.

## Dependencies
Depends on `Record.h`, `Types.h`, clang format/header-search/preprocessor types, LLVM callbacks, arrays, and strings.

## Integration points
Used by the standalone `clang-include-cleaner` tool and by other clients that want include analysis without using the tool.

## Risks
The API exposes conclusions more than explanations; callers needing reasoning must use lower-level callbacks. Header filtering semantics rely on caller-provided path predicates.

## Test/build signals
Build signals come from library and tool compilation; behavior is covered by include-cleaner unit/regression tests.
