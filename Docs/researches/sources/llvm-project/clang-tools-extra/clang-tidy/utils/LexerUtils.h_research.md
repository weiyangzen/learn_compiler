# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/LexerUtils.h

## Purpose
`LexerUtils.h` declares reusable lexer and source-location helpers for clang-tidy checks.

## Important APIs/data structures
- Token navigation helpers find previous and next tokens, with comment-skipping controls.
- Template helpers find previous or next token among multiple token kinds.
- `CommentToken` stores a source location and comment text.
- Range utilities collect comments, find token text, detect macro/directive hazards, and locate qualifier tokens.
- Statement/declaration utilities normalize statement end locations and noexcept insertion points.

## Control flow
The header exposes a mix of implemented functions and inline/template functions. Callers pass `SourceManager` and `LangOptions` so utilities can work in the current translation unit.

## Dependencies
It depends on Clang `ASTContext`, token kinds, `Lexer`, source locations, and LLVM function refs.

## Integration points
This header is a common dependency for clang-tidy fix-it code that must make precise token edits without reimplementing raw lexing.

## Risks
Many utilities return invalid locations or `std::nullopt` on macro, EOF, or lexer failure cases. Callers must treat failure as a reason to suppress automatic fixes.

## Test/build signals
Compilation validates template use against token kinds and Clang lexer APIs. Behavioral tests should assert both successful locations and failure behavior for macro-generated code.
