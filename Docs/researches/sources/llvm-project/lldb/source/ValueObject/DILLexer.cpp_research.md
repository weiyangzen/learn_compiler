# Research: sources/llvm-project/lldb/source/ValueObject/DILLexer.cpp

## Purpose

`DILLexer.cpp` tokenizes Data Inspection Language input into a `DILLexer` token stream. It recognizes identifiers, numeric literals, booleans, punctuation/operators, end-of-file, and DIL mode restrictions before the recursive-descent parser consumes the tokens.

## Important APIs/Data Structures

- `Token::GetTokenName` maps `Token::Kind` enum values to diagnostic/display names.
- `DILLexer::Create` lexes an entire input expression, validates every token against `lldb::DILMode`, and returns an initialized lexer or a `DILDiagnosticError`.
- `DILLexer::Lex` consumes one token from a `StringRef` remainder and records the token's spelling and source location.
- Static helpers `IsLetter`, `IsDigit`, `IsWord`, `IsNumberBodyChar`, `IsNumber`, and `IsNotAllowedByMode` encapsulate token recognition and mode policy.
- Recognized operator tokens include `&`, `->`, `::`, `:`, `(`, `[`, `-`, `%`, `.`, `+`, `)`, `]`, `/`, and `*`.

## Control Flow

`Create` loops until `Token::eof`, calling `Lex` with the original expression and mutable remainder. `Lex` trims leading whitespace, checks EOF, tries number recognition, then word/keyword recognition, then operator matching. Operator matching uses an ordered table so multi-character tokens such as `->` and `::` are attempted alongside single-character operators. If no token matches, the lexer returns a `DILDiagnosticError` at the current character position.

After each token is produced, `Create` calls `IsNotAllowedByMode`. Simple mode allows only identifiers, periods, and EOF. Legacy mode allows identifiers, integer constants, `.`, `->`, `*`, `&`, square brackets, and EOF. Full mode accepts all recognized tokens.

## Dependencies

The lexer depends on `lldb/ValueObject/DILLexer.h` for token and lexer declarations, `DILParser.h` for `DILDiagnosticError`, LLDB `Status` only indirectly through included headers, and LLVM `StringRef`, `StringSwitch`, `Expected`, and `Error` utilities.

## Integration Points

`DILParser.cpp` consumes `DILLexer` through current-token, lookahead, advance, reset, and token-index APIs declared in the lexer header. `DILEval.cpp` indirectly depends on lexer source locations because parser AST nodes propagate token locations into evaluator diagnostics. Mode enforcement here is the first line of defense for `eDILModeSimple`, `eDILModeLegacy`, and `eDILModeFull`.

## Risks

The numeric scanner is deliberately permissive: it accepts letters in number bodies and leaves detailed validation to parser conversion. That means malformed numeric tokens can lex successfully and fail later. `IsNumber` marks `0x...p...` and `...e...` forms as floating point, but exponent-sign handling depends on the token tail and can be subtle. Word tokens allow `$`, enabling register syntax, but the comment mentions only underscores after the first character while implementation allows `$` throughout. Mode restrictions can reject syntax before parsing, so adding parser features requires updating this file or they will remain unavailable in simple/legacy modes.

## Test/Build Signals

Within the listed files, parser compatibility is the main test signal: `DILParser.cpp` assumes token kinds, spellings, locations, lookahead, and EOF handling are stable. Useful checks for this file are lexing identifiers, `$` register-like names, booleans, integer and floating constants, `->`, `::`, brackets, arithmetic operators, unknown-token diagnostics, and mode rejections for simple and legacy DIL.
