# Research: sources/llvm-project/clang/lib/Edit/EditedSource.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Edit/EditedSource.cpp`
Maintains the merged edit state for a source file set: tracks `FileEdits`, prevents conflicting macro-argument rewrites across expansions, materializes “insert from range” by replaying current edits, adjusts removals to preserve token boundaries/whitespace, and emits final changes through `EditsReceiver`. Dependencies are `Commit`, `FileOffset`, `SourceManager`, `Lexer`, and LLVM containers/strings; integration role is the second stage after `Commit`, where validated edit intents become coalesced rewrite operations. Risks/study notes: whitespace/token-join heuristics are intentionally conservative, macro-argument conflict tracking can reject later commits, and the contiguous-merge path in `applyRewrites` has a suspicious `CurEnd.getWithOffset(...)` call whose return value is ignored and is worth checking.
