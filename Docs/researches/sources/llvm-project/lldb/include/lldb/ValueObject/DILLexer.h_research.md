# Research: sources/llvm-project/lldb/include/lldb/ValueObject/DILLexer.h

## Purpose
Declares the lexer for DIL expressions and the token representation consumed by the parser.

## Important APIs/Data Structures
`Token` stores `Kind`, spelling, and start position. Token kinds include punctuation/operators, identifiers, integer/float constants, boolean keywords, and `eof`. `DILLexer` stores the original expression, a token vector, and current token index.

## Control Flow
`DILLexer::Create` lexes an entire expression and returns either a ready lexer or an error. Parser code reads `GetCurrentToken`, advances with `Advance`, peeks with `LookAhead`, and uses `ResetTokenIdx` for tentative parsing rollback.

## Dependencies
Depends on `lldb-enumerations.h` for `DILMode`, LLVM `StringRef`, `Error`, `FormatVariadic`, and standard string/vector types.

## Integration Points
Feeds `DILParser`, and its LLVM format providers support clear diagnostics for token kinds and tokens.

## Risks
Lexer mode differences can change accepted syntax. Token locations are byte offsets in the original expression, so multibyte text or slicing errors can affect diagnostics. `ResetTokenIdx` asserts bounds.

## Test/Build Signals
Tests should cover every token kind, lookahead at EOF, invalid characters, mode-specific tokenization, and diagnostic formatting.
