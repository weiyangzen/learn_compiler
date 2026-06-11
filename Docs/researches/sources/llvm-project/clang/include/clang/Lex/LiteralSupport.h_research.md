# Research: sources/llvm-project/clang/include/clang/Lex/LiteralSupport.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/LiteralSupport.h`
- Purpose: declares semantic parsers/helpers for preprocessing literals after tokenization.
- Key APIs: `expandUCNs`, `isFunctionLocalStringLiteralMacro`, `tokenIsLikeStringLiteral`; `NumericLiteralParser`, `CharLiteralParser`, and `StringLiteralParser`.
- Important parser state: numeric parser tracks radix, suffix positions, exponent/period/fixed-point/user-defined suffix state, and target-dependent classification bits; string parser handles concatenation, char width, Pascal strings, evaluated vs unevaluated decoding, and UDL suffix token/offset tracking.
- Dependencies/integration: needs `SourceManager`, `DiagnosticsEngine`, `Preprocessor`, `TargetInfo`, and token kinds; used after lexing to turn raw spelling into semantic literal values.
- Risks/study notes: correctness is highly language-mode and target dependent; APIs expose overflow/error reporting rather than throwing, so callers must inspect `hadError`, suffix validity, and conversion status carefully.
