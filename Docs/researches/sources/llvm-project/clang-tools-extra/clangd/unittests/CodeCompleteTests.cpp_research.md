# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/CodeCompleteTests.cpp

## Purpose

This file is clangd's broad unit-test suite for code completion and signature help. It validates sema-backed completions, index-backed completions, result merging, ranking, snippets, include insertion, no-compile fallback completion, Objective-C completion, C++20/C++23 language features, and LSP rendering details.

## Important APIs and Data Structures

- `CodeCompleteResult`, `CodeCompletion`, `CodeCompleteOptions`, `SignatureHelp`, and `SignatureInformation` are the primary objects under test.
- Test helpers `completions(...)`, `completionsNoCompile(...)`, and `signatures(...)` build `TestTU` inputs, `CompilerInvocation`s, preambles, and invoke `codeComplete()` or `signatureHelp()`.
- `memIndex()` converts synthetic `Symbol` vectors into a `MemIndex`; `IndexRequestCollector` implements `SymbolIndex` to record `FuzzyFindRequest` scopes and filters.
- GMock matchers such as `named`, `kind`, `signature`, `snippetSuffix`, `insertInclude`, `origin`, `replacesRange`, and `deprecated` describe expected completion fields.
- `ASTSignals`, `SymbolQualitySignals`, `SymbolRelevanceSignals`, and `DecisionForestScores` are exercised through scoring callbacks and relevance/ranking tests.

## Control Flow

Most tests create annotated source with `^`, build a `TestTU`, optionally attach synthetic symbols or a dynamic `ClangdServer`, then assert on returned completions. The helper path uses `buildCompilerInvocation()`, `buildPreamble()`, and `codeComplete()` for normal parsing; no-compile tests call `codeComplete()` with no preamble and minimal `ParseInputs`.

The suite is organized by behavior clusters: ranking and limits, filtering, accessibility, snippets, qualification, sema/index merging, include insertion, documentation, signature help, index request formation, rendering, fix-its, insert/replace ranges, Objective-C, preamble behavior, implicit completion gating, concepts, explicit object parameters, and macro fuzzy matching.

## Dependencies

The file depends on clangd test infrastructure (`Annotations`, `TestTU`, `TestFS`, `TestIndex`, `Matchers`, `SyncAPI`), clangd production headers (`CodeComplete`, `ClangdServer`, `Compiler`, `Config`, `Quality`, `ASTSignals`), and index APIs (`SymbolIndex`, `MemIndex`, `SymbolOrigin`). It also uses Clang sema completion types, LLVM annotations/error helpers, threading primitives, and gtest/gmock.

## Integration Points

These tests cover the contract between clangd's completion engine and Clang sema, clangd's static/dynamic indexes, preamble reuse, config-driven options, LSP `CompletionItem` rendering, include-cleaner/header insertion logic, and `ClangdServer` async document workflows. They also verify that index request speculation and scope calculation match completion context.

## Risks

The suite is large and sensitive to Clang parser/sema behavior, scoring heuristics, platform-specific path handling, and optional build flags such as `CLANGD_DECISION_FOREST`. Many tests assert exact ordering or exact snippet text, so harmless rendering or ranking changes can create brittle failures. Preamble and dynamic-index tests involve asynchronous behavior and rely on explicit idle waits. C++23 explicit object parameter tests document known TODO/incorrect cases, so they should be treated as regression boundaries rather than complete language support.

## Test and Build Signals

Passing this file signals that clangd completion works across core C++, Objective-C, preprocessor, index, and LSP rendering paths. Important failure signals include missing parser runs, changed result ordering, wrong include insertion text, unexpected snippets, incorrect active signature/parameter, duplicated sema/index results, and malformed insert/replace ranges. It is built as part of clangd unittests and depends on the clangd test support libraries and feature flags enabled in the build.
