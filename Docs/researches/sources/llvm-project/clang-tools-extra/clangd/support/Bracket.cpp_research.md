# Research: sources/llvm-project/clang-tools-extra/clangd/support/Bracket.cpp

## Purpose

Pairs parentheses, braces, and square brackets in clangd pseudo-parser token streams.

## Important APIs and Data Structures

`Bracket` records kind, direction, and token index. `findBrackets()`, `simplePairBrackets()`, `applyPairings()`, and public `pairBrackets()` implement discovery and token annotation.

## Control Flow

`pairBrackets()` finds bracket tokens, greedily pairs matching open/close brackets with a stack-like algorithm, and writes relative `Pair` offsets back into the corresponding `Token` objects.

## Dependencies

Depends on clangd `TokenStream` and clang token kinds.

## Integration Points

Used by pseudo-parser support code that needs bracket matching without a full clang AST.

## Risks

Mismatched, interleaved, or preprocessor-distorted brackets may remain unpaired; callers must tolerate `Token::pair()` returning null.

## Test and Build Signals

Signals are token/pseudoparser tests for balanced, nested, mismatched, and mixed bracket streams.
