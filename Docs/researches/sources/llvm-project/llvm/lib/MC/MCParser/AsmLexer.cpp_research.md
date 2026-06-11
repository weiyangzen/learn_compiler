# Research: sources/llvm-project/llvm/lib/MC/MCParser/AsmLexer.cpp

Source group: `group-006358-6b64de7a9c8e`
Grouped report: `Docs/researches/groups/group-006358-6b64de7a9c8e_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/AsmLexer.cpp`
Purpose: target-configurable lexer for assembly source. It tokenizes identifiers, integers, floats, strings, comments, separators, and target-specific lexical variants for MASM, Motorola syntax, and HLASM.

Important symbols/configuration:
- `AsmToken` exposes location helpers (`getLoc`, `getEndLoc`, `getLocRange`) and `dump` for debugging.
- `AsmLexer` constructor derives policy from `MCAsmInfo`: `AllowAtInIdentifier`, `LexMotorolaIntegers`, plus many later branches on `MAI` methods (`shouldAllowAdditionalComments`, `isHLASM`, `doesAllowDollarAtStartOfIdentifier`, etc.).
- `setBuffer` requires a null-terminated buffer and optionally sets a starting pointer and EOF statement behavior.
- Error handling is centralized in `ReturnError`, which also returns an `AsmToken::Error`.
- Numeric lexing is the densest logic:
  - `LexFloatLiteral` and `LexHexFloatLiteral` parse decimal and hex floats.
  - `LexDigit` handles MASM radix suffixes, MASM default-radix mode, Motorola `$` hex and `%` binary, HLASM decimal behavior, standard `0b`, `0x`, octal/hex ambiguity, ignored integer suffixes, and promotion to `BigNum` when outside signed 64-bit.
  - Helpers `SkipIgnoredIntegerSuffix`, `doHexLookAhead`, `findLastDigit`, `intToken`, `radixName` support this state machine.
- `LexIdentifier`, `LexSlash`, `LexLineComment`, `LexSingleQuote`, `LexQuote`, `LexUntilEndOfStatement`, `LexUntilEndOfLine` cover syntax variants and comment-consumer callbacks.
- `peekTokens` snapshots lexer state with `SaveAndRestore`, allowing lookahead for `#` hash-directive disambiguation in `LexToken`.
- `LexToken` is the master dispatcher; it manages start-of-line/start-of-statement state, multi-character operators, whitespace skipping, comment/separator handling, EOF behavior, and per-character dispatch.

Dependencies/integration:
- Driven almost entirely by `MCAsmInfo`; the same lexer binary adapts to multiple assembler syntaxes through target flags.
- Emits `SMLoc`/`SMRange` anchored tokens used by parser and diagnostics.
- Comment callbacks and hash-directive detection suggest integration with higher-level parsers/preprocessor-like handling rather than pure token streaming.

Risks:
- Lexer correctness is highly stateful: `IsAtStartOfLine`, `IsAtStartOfStatement`, `SkipSpace`, `IsPeeking`, and `CurPtr` all affect classification. Small regressions can change comment vs directive vs identifier parsing.
- Numeric parsing has many dialect-specific ambiguities, especially MASM suffixes/default radix and `0b` vs backward-label syntax. The code explicitly preserves older parser compatibility in a few places.
- Null-terminated buffer requirement is strict; callers violating it risk out-of-bounds reads because many loops dereference `*CurPtr` directly.

Study notes:
- Read `LexToken` first for control flow, then `LexDigit` for the most target-specific complexity.
- The lexer is not “generic assembly”; it is a policy engine parameterized by `MCAsmInfo`.
- `peekTokens` plus `SaveAndRestore` is the main mechanism for context-sensitive tokenization without permanently consuming input.
