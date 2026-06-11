# Research: sources/llvm-project/clang/include/clang/AST/RawCommentList.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/RawCommentList.h`
Comment ingestion and attachment layer for raw source comments. `RawComment` classifies comment forms, caches raw/brief text, exposes formatting and parsing into `comments::FullComment`, and tracks attachment/trailing-comment state; `RawCommentList` indexes comments by `FileID` and offset. Dependencies span source management, diagnostics, preprocessing, allocator support, and AST serialization friends (`ASTReader`/`ASTWriter`). Risks include cached mutable state, comment-merging behavior, and source-text edge cases such as unsupported splices and formatting heuristics.
