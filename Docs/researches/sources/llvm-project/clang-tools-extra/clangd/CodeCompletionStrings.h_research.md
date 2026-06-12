# Research: sources/llvm-project/clang-tools-extra/clangd/CodeCompletionStrings.h

## Purpose
This header declares the formatting helpers that extract user-visible completion details from clang `CodeCompletionString` and comments. It keeps low-level chunk/comment interpretation behind a narrow API used by code completion and signature help.

## Important APIs and Data Structures
The key functions are `getDocComment()`, `getDeclComment()`, `getSignature()`, `formatDocumentation()`, and `getReturnType()`. Parameters include `ASTContext`, `CodeCompletionResult`, `NamedDecl`, `CodeCompletionString`, result kind, cursor kind, and policy booleans for header comments and argument inclusion. Outputs are plain strings for display signature, snippet suffix, documentation, required qualifiers, and return type.

## Control Flow
Callers obtain a clang completion string from Sema, then call `getSignature()` to split it into display and insertion pieces. Documentation flows through `getDocComment()` or `getDeclComment()`, then `formatDocumentation()` combines comments with annotations. `getReturnType()` is a simple extractor for LSP detail fields.

## Dependencies
The header depends on clang Sema code-completion declarations and forward-declares `ASTContext`. It intentionally does not expose clangd completion result types, making it reusable by both completion-item construction and signature-help processing.

## Integration Points
`CodeComplete.cpp` is the primary consumer. The functions are part of clangd's adaptation layer from clang-native completion data to protocol-facing `CodeCompletion` and `SignatureInformation`. Documentation output is later parsed into clangd markup documents and rendered as plain text or markdown.

## Risks
Because these APIs traffic in raw strings and out-parameters, callers must pass non-null output pointers and interpret snippet suffixes consistently. The `CommentsFromHeaders` parameter documents a workaround for stale-header comment parsing; misuse can reintroduce crashes or missing docs. Changes to clang chunk kinds or LSP snippet rules require synchronized implementation updates.

## Test and Build Signals
Header-level build signals include successful compilation against clang `CodeCompleteConsumer`. Behavioral coverage should verify expected signature/snippet/return/doc strings for representative clang completion strings and comment-format policies.
