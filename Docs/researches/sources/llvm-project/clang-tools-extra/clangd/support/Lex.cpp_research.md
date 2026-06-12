# Research: sources/llvm-project/clang-tools-extra/clangd/support/Lex.cpp

## Purpose

Implements raw lexing, token cooking, and generic language option setup for clangd pseudo-parser token streams.

## Important APIs and Data Structures

`lex()`, `cook()`, `genericLangOpts()`, and `stripComments()` produce and transform `TokenStream` data. `LexFlags::StartsPPLine` and `NeedsCleaning` drive later directive parsing and cleaning.

## Control Flow

`lex()` runs clang's raw lexer, records token text, line, indentation, flags, and original indexes. `cook()` removes escaped newlines/trigraphs, expands UCNs in identifiers, classifies identifiers as keywords, and splits `>>`. `genericLangOpts()` enables tolerant keyword handling.

## Dependencies

Depends on clang lexer, literal support, identifier table, source locations, token kinds, and LLVM allocator/string utilities.

## Integration Points

Feeds DirectiveTree, pseudo-parser, bracket pairing, and refactor helpers that need source-level token streams.

## Risks

Raw tokens reference the original source buffer unless copied into payload storage; lifetime must be preserved. Cooking deliberately approximates preprocessing rather than fully performing it.

## Test and Build Signals

Signals are token stream tests for comments, PP-line flags, escaped newlines, UCNs, trigraphs, keyword cooking, and `>>` splitting.
