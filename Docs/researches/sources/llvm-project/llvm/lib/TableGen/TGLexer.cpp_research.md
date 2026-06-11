# Research: sources/llvm-project/llvm/lib/TableGen/TGLexer.cpp

Source group: `group-006396-ec7df90b0588`
Grouped report: `Docs/researches/groups/group-006396-ec7df90b0588_research.md`

## `sources/llvm-project/llvm/lib/TableGen/TGLexer.cpp`
This is the TableGen lexer implementation, including includes, comments, literals, bang operators, and a small preprocessor.

- Purpose: tokenize `.td` source buffers from `SourceMgr`, manage include transitions, and implement `#ifdef/#ifndef/#else/#endif/#define`.
- Important symbols/configuration:
  - `isValidIDChar()` and `lexMacroName()` define identifier/macro syntax.
  - `LexToken()` is the main dispatcher over punctuation, identifiers, numbers, strings, comments, `include`, `$var`, code fragments, and `!operators`.
  - `LexIdentifier()` maps keywords and handles `include` specially through `LexInclude()`.
  - `LexNumber()` supports decimal, hex (`0x`), and binary (`0b`) literals, with binary returning `BinaryIntVal`.
  - `LexBracket()` recognizes `[{ ... }]` code fragments.
  - `LexExclaim()` maps textual bang operators to `tgtok` enum values; this must stay aligned with parser/operator support.
  - Preprocessor flow is implemented by `prepIsDirective`, `lexPreprocessor`, `prepSkipRegion`, `prepSkipDirectiveEnd`, `prepExitInclude`, and `prepReportPreprocessorStackError`.
- Dependencies:
  - Uses `SourceMgr`/`MemoryBuffer` for buffer management and include tracking.
  - Diagnostics are emitted through TableGen error helpers.
  - `strtoull`/`strtoll` and `errno` handle numeric conversion/range checking.
- Integration role:
  - Front-end entry point before parsing; it defines the token vocabulary and the exact lexical/preprocessor behavior the parser sees.
  - Include/dependency tracking also feeds build integration through `Dependencies`.
- Risks:
  - Preprocessor support is intentionally limited: only macro presence, no macro expansion, and only comments/whitespace allowed after directives.
  - Preprocessor control stacks are file-local across includes; unmatched directives across include boundaries are rejected by design.
  - `LexExclaim()` token mapping must stay synchronized with parser support and semantic implementation in `Record.cpp`.
  - Number lexing has nuanced behavior around identifiers starting with digits after paste-like constructions.
  - Code fragment and comment lexing can span buffers/lines and fail hard on unterminated constructs.
- Study notes:
  - Read `LexToken()` first to understand token classes.
  - Then study `lexPreprocessor()` plus `prepSkipRegion()`; that is the nontrivial control-flow in this file.
  - `processEOF()` is important for understanding how include-file exits re-enter the parent buffer.
