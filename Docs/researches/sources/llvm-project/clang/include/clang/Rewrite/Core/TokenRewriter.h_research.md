# Research: sources/llvm-project/clang/include/clang/Rewrite/Core/TokenRewriter.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Rewrite/Core/TokenRewriter.h`
- Purpose: token-granular rewrite utility that tracks raw tokens for one file rather than arbitrary character edits.
- Important symbols: `TokenList`, `TokenAtLoc`, `ScratchBuf`, `AddTokenBefore`, `AddTokenAfter`, private `AddToken`/`RemapIterator`.
- Dependencies/integration/risk: depends on lexed `Token`s, `SourceManager`, `LangOptions`, and scratch storage for synthesized tokens; list/map dual bookkeeping means token-location uniqueness and iterator remapping are the main invariants.
