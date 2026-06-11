# Research: sources/llvm-project/clang/test/Index/comment-with-preamble.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/comment-with-preamble.c`
Purpose: regression that reparsing with a preamble does not truncate a raw doc comment before `Foo`. Key points: `//!` comment text includes UTF-8 punctuation, and checks `RawComment`, `RawCommentRange`, and `BriefComment` through `c-index-test -test-load-source-reparse`, so it specifically guards comment retention across preamble/editing flows.
