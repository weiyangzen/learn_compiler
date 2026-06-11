# Research: sources/llvm-project/clang/lib/Rewrite/TokenRewriter.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/Rewrite/TokenRewriter.cpp`
- Purpose: token-oriented rewrite helper that tokenizes a file in raw/whitespace-preserving mode and lets callers insert synthetic tokens before existing ones.
- Important symbols: `TokenRewriter` constructor, `AddToken`, `AddTokenBefore`, `RemapIterator`; storage is `TokenList` plus `TokenAtLoc`.
- Dependencies/integration: uses raw `Lexer`, `ScratchBuffer`, `SourceManager`, and `Token`; complements text rewriting with a token list abstraction.
- Risks/study notes: inserted tokens are given `tok::unknown` and are not relexed into precise token kinds; location-to-iterator mapping assumes unique token locations and uses a linear/list-plus-map design the code itself labels “horrible”.
