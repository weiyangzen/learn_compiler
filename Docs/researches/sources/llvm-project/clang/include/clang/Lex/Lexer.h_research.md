# Research: sources/llvm-project/clang/include/clang/Lex/Lexer.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/Lexer.h`
- Purpose: main C-family lexer interface, supporting normal preprocessing lexing, raw lexing, pragma lexing, dependency-directive lexing, token spelling/location utilities, and preamble computation.
- Key state: buffer pointers (`BufferStart`, `BufferPtr`, `BufferEnd`), source position (`FileLoc`), `LangOptions` reference, line/comment/pragma modes, extended token mode, conflict-marker tracking, and optional dependency-directive token stream.
- Major APIs: constructors for PP-managed and raw lexers, `Lex`, `LexFromRawLexer`, token/comment/whitespace retention controls, `ReadToEndOfLine`, diagnostics/location helpers, extensive static utilities (`getSpelling`, `getRawToken`, `ComputePreamble`, macro-expansion location helpers, source extraction).
- Dependencies/integration: directly bound to `PreprocessorLexer`, `Preprocessor`, clang `Token`, `LangOptions`, `SourceManager`, and dependency scanning infrastructure; this is a core frontend boundary.
- Risks/study notes: many correctness-sensitive cases are surfaced here: trigraphs, escaped newlines, UCN/UTF-8 identifiers, raw/source spellings, macro location mapping, include completion, and conflict markers. The header shows large API breadth; implementation complexity will be in the unseen `.cpp`.
