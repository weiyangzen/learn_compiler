# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ParsedASTTests.cpp

## Purpose
This file tests clangd's `ParsedAST` construction and related TU-building behavior. It covers top-level declaration collection, token streams, clang-tidy interaction, compiler invocation tolerance, macro reference collection, include patching, header guard/self-include handling, pragma mark discovery, non-AST assembly input, and preamble target reuse.

## Important APIs/Data Structures
- `ParsedAST::build()`, `TestTU::build()`, `buildCompilerInvocation()`, and `buildPreamble()` are central build APIs.
- `ParsedAST` accessors under test include `getLocalTopLevelDecls()`, `getTokens()`, `getMacros()`, `getIncludeStructure()`, `getDiagnostics()`, `getMarks()`, `getSourceManager()`, and `getPreprocessor()`.
- Matchers `declNamed`, `declKind`, `withTemplateArgs`, `pragmaTrivia`, `eqInc`, and `diag` provide AST/include/diagnostic assertions.
- Helper functions `guard()`, `once()`, and `mainIsGuarded()` generate and inspect header guard forms.
- `MockFS`, `ParseInputs`, `StoreDiags`, and `IgnoreDiagnostics` are used for lower-level build scenarios.

## Control Flow
The top-level declaration tests build small TUs and assert only local explicit declarations are collected. Token tests verify expanded and spelled token buffers after preambles and clang-tidy checks. Macro tests collect macro reference offsets and compare them to annotations. Include patch tests build a baseline preamble, then rebuild with added or deleted includes and compare include structures. Header-guard tests vary self-inclusion placement and guard style to assert diagnostics and `HeaderSearchInfo` state. The final tests cover pragma mark extraction, graceful refusal to build assembly ASTs, and reusing the preamble target triple when compile flags change.

## Dependencies
The file depends on clangd AST/compiler/diagnostics/header/preamble/source/test utilities, clang-tidy test hooks, clang AST/source/token APIs, LLVM annotations and expected-error matchers, and gtest/gmock.

## Integration Points
`ParsedAST` is the common substrate for most clangd features. These tests connect compile-command parsing, virtual filesystem inputs, preamble reuse, token recording, macro indexing, include-structure tracking, diagnostics, and config-controlled diagnostics behavior.

## Risks
- Header guard and self-include cases are subtle and depend on preamble boundaries and Clang `HeaderFileInfo` behavior.
- Include patch assertions compare source locations and include graph metadata; changes in include collection can have broad effects.
- Macro-reference expectations deliberately exclude some macro spellings, so production collector changes require careful review.
- Target mismatch handling intentionally prefers the preamble target, which can be surprising if compile commands change.

## Test/Build Signals
Passing tests signal that `ParsedAST` remains a reliable source of declarations, tokens, macros, includes, diagnostics, and preamble-derived state. Failures often indicate regressions in AST build plumbing rather than a single user-facing feature.
