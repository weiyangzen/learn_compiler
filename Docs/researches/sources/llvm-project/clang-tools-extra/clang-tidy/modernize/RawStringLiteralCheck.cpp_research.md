# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/RawStringLiteralCheck.cpp

## Purpose
Implements `modernize-raw-string-literal`, converting suitable escaped ordinary string literals into raw string literals.

## Important APIs/Data Structures
Uses `StringLiteral`, lexer source extraction, a `CharsBitSet` of disallowed bytes, delimiter construction helpers, and optional user-defined suffix detection through raw token lexing.

## Control Flow
The constructor populates disallowed control and non-ASCII characters. The matcher binds non-predefined `stringLiteral` nodes. `check` skips macros, verifies the literal is ordinary, not already raw, has only supported escapes, and does not contain disallowed bytes. It builds a collision-free delimiter based on `DelimiterStem`, preserves UDL suffixes, and emits a replacement only if the raw form is not longer unless `ReplaceShorterLiterals` is enabled.

## Dependencies
Depends on AST matchers, `SourceManager`, `LangOptions`, `Lexer`, `StringRef`, and `<optional>`.

## Integration Points
Registered as `modernize-raw-string-literal`. Options are `DelimiterStem` and `ReplaceShorterLiterals`.

## Risks
The implementation explicitly does not handle wide, UTF, or `u8` literals. Delimiter collision logic must match raw string syntax exactly. Length comparison uses token length, so escaped spelling details matter.

## Test/Build Signals
Tests should cover escapes, already raw literals, delimiter collisions, UDL suffixes, macros, disallowed control/non-ASCII bytes, and the shorter-literal option.
