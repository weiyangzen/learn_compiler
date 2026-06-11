# Research: sources/llvm-project/clang/lib/Rewrite/Rewriter.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/Rewrite/Rewriter.cpp`
- Purpose: core text-rewrite engine for file-backed source edits, range sizing, rewritten text extraction, indentation-aware insertion, and writing changed files back to disk.
- Important symbols: `getRangeSize`, `getRewrittenText`, `getEditBuffer`, `InsertText`, `InsertTextAfterToken`, `RemoveText`, `ReplaceText`, `IncreaseIndentation`, `overwriteChangedFiles`.
- Dependencies/integration: relies on `SourceManager`, `Lexer::MeasureTokenLength`, LLVM `RewriteBuffer`, and `writeToOutput`; buffers are keyed by `FileID` and mapped back through source offsets.
- Risks/study notes: operations only work on “rewritable” locations in a single file; range math must account for prior edits via `RewriteBuffer::getMappedOffset`; `overwriteChangedFiles` explicitly disables LLVM sandboxing for output, which is operationally sensitive.
