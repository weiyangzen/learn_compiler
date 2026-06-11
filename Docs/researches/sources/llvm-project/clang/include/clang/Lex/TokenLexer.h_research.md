# Research: sources/llvm-project/clang/include/clang/Lex/TokenLexer.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/TokenLexer.h`

- **Purpose:** Lexer over token buffers rather than character buffers, used for macro expansion, reinjected token streams, and pragma-generated token sequences.
- **Important symbols / deps:** Tracks the macro being expanded, actual macro arguments, source locations for expansion bookkeeping, token ownership, reinjection flag, and whether further macro expansion is disabled. Key operations are `Init(...)`, `Lex(Token&)`, `peekNextPPToken()`, `ExpandFunctionArguments()`, token pasting via `pasteTokens`, and variadic-macro helpers such as `MaybeRemoveCommaBeforeVaArgs`.
- **Integration / risks / study notes:** `Preprocessor` swaps between `PreprocessorLexer` and `TokenLexer` on its active stack, so source-location fidelity here is critical. The header shows explicit support for Microsoft comment-paste behavior, `__VA_OPT__` stringification/charification, and macro-argument source remapping. Bugs in ownership or cached-token coordination would likely surface as hard-to-debug expansion/relex issues.
