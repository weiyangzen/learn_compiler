# Research: sources/llvm-project/clang/include/clang/Rewrite/Core/Rewriter.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Rewrite/Core/Rewriter.h`
- Purpose: main high-level text rewrite facade over per-file `llvm::RewriteBuffer`s.
- Important symbols: `RewriteOptions`, `InsertText*`, `RemoveText`, `ReplaceText`, `IncreaseIndentation`, `getEditBuffer`, `overwriteChangedFiles`; `isRewritable` gates edits to raw file locations.
- Dependencies/integration/risk: built around `SourceManager`, `LangOptions`, and `FileID`; comments explicitly note `RemoveLineIfEmpty` can corrupt buffers due to indexing bugs and is inefficient, so callers should prefer explicit range management.
