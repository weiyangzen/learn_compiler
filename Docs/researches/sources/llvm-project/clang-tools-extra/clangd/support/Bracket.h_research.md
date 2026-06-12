# Research: sources/llvm-project/clang-tools-extra/clangd/support/Bracket.h

## Purpose

Declares the bracket-pairing entry point for pseudo-parser token streams.

## Important APIs and Data Structures

The exported API is `void pairBrackets(TokenStream &)`, which mutates tokens by setting their `Pair` offsets.

## Control Flow

Callers lex or derive a `TokenStream`, finalize it, then call `pairBrackets()` before grammar or structural analysis that needs matching delimiters.

## Dependencies

Depends on `Token.h` and clangd support namespace conventions.

## Integration Points

Integrated by pseudo-parser code that shares `TokenStream` as the common lexical abstraction.

## Risks

The header exposes mutation but not pairing diagnostics, so error reporting must be handled by higher layers.

## Test and Build Signals

Signals are compile coverage of users including this header and tests that inspect token pair offsets.
