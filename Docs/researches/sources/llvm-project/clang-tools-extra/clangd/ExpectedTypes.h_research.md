# Research: sources/llvm-project/clang-tools-extra/clangd/ExpectedTypes.h

## Purpose
Declares a compact, stable-ish type encoding used to compare expected types with completion-result types for completion ranking.

## Important APIs and Data Structures
`OpaqueType` wraps an opaque string representation. It can be built from a `CodeCompletionResult` or from a clang `QualType`, exposes `raw()`, and supports equality/inequality.

## Control Flow
Callers derive an `OpaqueType` from completion context preferred types and from candidate completion results, then compare raw encodings for equivalence.

## Dependencies
Depends on clang `Type`, `CodeCompletionResult`, and LLVM `StringRef`.

## Integration Points
Feeds code-completion relevance signals, including whether a symbol type matches the preferred contextual type. The string form can be stored in indexes.

## Risks
The encoding is explicitly opaque and may change. It intentionally approximates C++ conversion behavior, so equality is a ranking hint rather than language-lawyer convertibility.

## Test and Build Signals
Tests should cover numeric type folding, references, arrays, functions returning types, dependent/null types returning `nullopt`, and cross-AST equality for equivalent declarations.
