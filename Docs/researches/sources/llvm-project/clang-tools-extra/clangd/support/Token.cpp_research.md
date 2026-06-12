# Research: sources/llvm-project/clang-tools-extra/clangd/support/Token.cpp

## Purpose

Implements printing, finalization, generic language defaults, and comment stripping for clangd token streams.

## Important APIs and Data Structures

`operator<<` overloads for `Token`, `TokenStream`, and `Token::Range`; `TokenStream::TokenStream()`, `finalize()`, `isFinalized()`, `print()`, `genericLangOpts()`, and `stripComments()` are central.

## Control Flow

A token stream starts with a leading eof sentinel, accepts pushed tokens, and `finalize()` appends a trailing eof sentinel while exposing the interior slice. Printing reconstructs readable source spacing from token line/indent metadata.

## Dependencies

Depends on `Token.h`, clang language options, LLVM string escaping/formatting, and token names.

## Integration Points

Used by pseudo-parser diagnostics, directive stripping, lex/cook transforms, and refactor helper text processing.

## Risks

Consumers must not access or mutate streams before finalization except through `push()`. Token text lifetime is managed externally or through payloads.

## Test and Build Signals

Signals are token unit tests for sentinels, indexing, printing, language defaults, and comment stripping.
