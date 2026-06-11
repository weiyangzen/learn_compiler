# Research: sources/llvm-project/clang/include/clang/Lex/ScratchBuffer.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/ScratchBuffer.h`

- **Purpose:** Provides temporary source-backed storage for synthesized token text such as builtin macro expansions and pasted tokens.
- **Important symbols / deps:** Maintains a current scratch allocation (`CurBuffer`, `BytesUsed`) plus `BufferStartLoc` in the `SourceManager`. Public API is `getToken(const char *Buf, unsigned Len, const char *&DestPtr)`, with internal growth via `AllocScratchBuffer`.
- **Integration / risks / study notes:** `Preprocessor::CreateString` and related token-synthesis paths depend on this to hand back `SourceLocation`s that behave like normal source-backed tokens. Correct location accounting matters because diagnostics and later lexing rely on these synthetic buffers being represented consistently.
