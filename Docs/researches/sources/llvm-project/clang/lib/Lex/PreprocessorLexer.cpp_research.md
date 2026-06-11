# Research: sources/llvm-project/clang/lib/Lex/PreprocessorLexer.cpp

Source group: `group-004949-6f617d5897ff`
Grouped report: `Docs/researches/groups/group-004949-6f617d5897ff_research.md`

## `sources/llvm-project/clang/lib/Lex/PreprocessorLexer.cpp`
Purpose: small adapter layer for file-backed preprocessor lexers, mainly handling include-filename lexing mode and file lookup.

- Important symbols/configuration:
  - `PreprocessorLexer::PreprocessorLexer` captures `InitialNumSLocEntries`.
  - `LexIncludeFilename` toggles `ParsingFilename` around a lex operation and dispatches either raw lexing or full preprocessing based on `LexingRawMode`.
  - `getFileEntry` maps `FileID` back through `SourceManager`.
- Dependencies:
  - Depends directly on `Preprocessor`, `SourceManager`, and token types.
- Integration role:
  - Supports include/header-name parsing from file lexers, especially where header-name tokenization rules differ from normal preprocessing tokenization.
  - `ParsingFilename` is a guard used by higher-level logic to avoid recursive filename parsing during constructs like nested `__has_include`.
- Risks:
  - Reentrancy is explicitly guarded with `assert(ParsingFilename == false)`.
  - Choosing `IndirectLex` vs `PP->Lex` affects whether macro expansion happens during filename parsing; bugs here would break include semantics or conditional builtin checks.
- Study notes:
  - Minimal file, but important because `LexHeaderName` in `Preprocessor.cpp` relies on this mode switch.
  - `InitialNumSLocEntries` suggests some consumers care about source-location growth across the lexer lifetime, though this file itself does not use it further.
