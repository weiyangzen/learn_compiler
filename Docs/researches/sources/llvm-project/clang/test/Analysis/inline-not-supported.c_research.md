# Research: sources/llvm-project/clang/test/Analysis/inline-not-supported.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inline-not-supported.c`
Purpose: codifies cases the analyzer intentionally does not inline: varargs functions, vararg blocks, and global blocks. Important symbols are `foo`, `baz`, `qux`, and `test_analyzer_is_running`, where the last function proves the analyzer still emits ordinary null-deref diagnostics in the same run. Dependency is `-fblocks` with the core checker. Risk/study note: if unsupported-call inlining behavior changes, these `no-warning` expectations flip from design choice to regression detector.
