# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/CodeCompletionStringsTests.cpp

## Purpose

This file unit-tests conversion from Clang `CodeCompletionString` chunks into clangd-facing signatures, snippets, return types, and documentation. It focuses on small string-formatting rules that feed completion item rendering.

## Important APIs and Data Structures

- `CompletionStringTest` owns a `GlobalCodeCompletionAllocator`, `CodeCompletionTUInfo`, and `CodeCompletionBuilder` for constructing synthetic `CodeCompletionString` instances.
- `getSignature()` fills a human-readable signature string and an LSP snippet suffix from chunk sequences.
- `getReturnType()`, `formatDocumentation()`, and `getDeclComment()` are tested for result type selection, annotation/comment formatting, and invalid UTF-8 handling.
- Clang chunk kinds such as `CK_LeftParen`, `CK_Comma`, `CK_RightParen`, `CK_HorizontalSpace`, `CK_Equal`, and `CK_SemiColon` drive formatting behavior.

## Control Flow

Each test builds a completion string using `CodeCompletionBuilder`, calls `computeSignature()` or documentation helpers, and compares exact strings. Function tests include placeholder numbering, optional default arguments, snippet escaping, pattern completion cursor placement, dropping function call arguments, informative qualifiers, and Objective-C selector fragments.

## Dependencies

The file depends on `CodeCompletionStrings.h`, `TestTU.h`, Clang sema completion types, gtest, and gmock. `TestTU` is only used for the `getDeclComment()` invalid UTF-8 regression test.

## Integration Points

The tested helpers sit between Clang's completion callback data and clangd's `CodeCompletion`/LSP item rendering. Changes here affect snippets, signature help-like labels, documentation text, Objective-C selector display, and default argument behavior throughout completion.

## Risks

The assertions are exact string comparisons, so small formatting changes can break tests. Snippet escaping must preserve LSP placeholder semantics for `$`, `}`, and backslash. Optional chunks for default parameters intentionally appear in signatures but not snippets, which is easy to regress. Objective-C methods use typed and informative chunks differently depending on completion position.

## Test and Build Signals

Passing tests indicate stable conversion of Clang completion strings into clangd signature/snippet/documentation fields. Failures usually signal user-visible completion item formatting regressions rather than parser or index failures.
