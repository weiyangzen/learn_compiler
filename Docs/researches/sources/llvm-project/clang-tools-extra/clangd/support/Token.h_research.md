# Research: sources/llvm-project/clang-tools-extra/clangd/support/Token.h

## Purpose

Declares clangd's retained token and token-stream abstraction for pseudo-parsing one source file.

## Important APIs and Data Structures

Defines `Token`, `Token::Range`, `TokenStream`, `LexFlags`, `lex()`, `genericLangOpts()`, `cook()`, and `stripComments()`.

## Control Flow

Lexing creates raw tokens that point into source text; later passes derive new finalized streams, preserve payload ownership, use original indexes, and annotate flags or bracket pairs.

## Dependencies

Depends on clang token/language kinds, LLVM array refs/forward compatibility/raw streams, and standard memory/vector facilities.

## Integration Points

Integrated by the pseudo-parser, directive tree, bracket pairing, and refactor code needing lightweight tokenization.

## Risks

Token streams are single-file and not SourceManager-aware; macro expansion, includes, and precise multi-file locations are intentionally outside the abstraction.

## Test and Build Signals

Signals are compile coverage plus tests for token ranges, payload lifetimes, raw/cooked token transformations, and bracket pairing.
