# Research: sources/llvm-project/clang/include/clang/Lex/PreprocessorLexer.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/PreprocessorLexer.h`

- **Purpose:** Abstract base for lexers that feed the preprocessor from a file-like source while preserving preprocessor-specific state.
- **Important symbols / deps:** Stores `Preprocessor *PP`, owning `FileID`, raw-mode/directive/filename flags, `MultipleIncludeOpt MIOpt`, and a `SmallVector<PPConditionalInfo>` conditional stack. Core virtual hooks are `IndirectLex(Token&)` and `getSourceLocation()`.
- **Integration / risks / study notes:** `Preprocessor` treats this as the current file-side lexer abstraction, distinct from `TokenLexer` for macro streams. Conditional stack helpers (`pushConditionalLevel`, `popConditionalLevel`, `peekConditionalLevel`) are the shared storage that preamble recording/replay relies on. Raw mode semantics are important: no macro expansion, no callback traffic, no diagnostics, and no include-stack popping.
