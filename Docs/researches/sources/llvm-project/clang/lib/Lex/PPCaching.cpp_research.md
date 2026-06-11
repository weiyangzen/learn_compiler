# Research: sources/llvm-project/clang/lib/Lex/PPCaching.cpp

Source group: `group-004947-a52749ea9cad`
Grouped report: `Docs/researches/groups/group-004947-a52749ea9cad_research.md`

## `sources/llvm-project/clang/lib/Lex/PPCaching.cpp`
Purpose: implements token caching/backtracking support inside `Preprocessor`, used for lookahead and reparsing without re-entering the underlying lexer stack incorrectly.

Important symbols and behavior:
- `LastBacktrackPos` decodes stored backtrack positions; negative encoding (`~pos`) marks “unannotated” mode.
- `EnableBacktrackAtThisPos` records current cached position, optionally snapshots unannotated token state, and enters caching mode.
- `CommitBacktrackedTokens` cancels the most recent backtrack frame without rewinding.
- `Backtrack` rewinds `CachedLexPos`, optionally restores unannotated token cache, and recomputes current lexer kind.
- `CachingLex` serves tokens from `CachedTokens` when possible; otherwise it exits caching mode, lexes normally, and re-caches if backtracking is active.
- `PeekAhead` force-fills cache up to `N` tokens ahead.
- `AnnotatePreviousCachedTokens` collapses a token sequence already cached into one annotation token, with a safety assert that no backtrack position points into the replaced range.
- `ReplacePreviousCachedToken` swaps the last cached token for a provided token sequence.

Dependencies:
- Relies on `Preprocessor` internal fields: `CachedTokens`, `CachedLexPos`, `BacktrackPositions`, `UnannotatedBacktrackTokens`, lexer callbacks, include/macro stack state, and `LexLevel`.
- Uses `Token` source-location comparisons and annotation-token invariants.

Integration role:
- Infrastructure for parser/preprocessor lookahead.
- Preserves token streams across tentative parsing and annotation formation.

Risks:
- State machine is subtle: caching mode, backtrack stack, lexer callback, and unannotated-token snapshots must stay consistent.
- Assertions indicate strong invariants around nesting and annotation boundaries; logic bugs here would manifest as desynchronized token streams.
- `PeekAhead` temporarily exits/re-enters caching mode and mutates caches even for read-like access.

Study notes:
- Understand the two modes separately: normal caching vs backtracking with retained tokens.
- “Unannotated” backtracking exists to preserve pre-annotation token sequences, which matters when the parser later rewrites them.
