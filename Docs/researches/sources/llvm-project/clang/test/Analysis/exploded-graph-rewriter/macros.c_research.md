# Research: sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/macros.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/macros.c`
- Purpose: tests source-location rendering for macro spelling vs expansion.
- Important symbols: `NULL` macro, `foo`, `CHECK` expectations on spelling location links.
- Integration/risk notes: line numbers at the top are intentionally fragile because the output is checked against exact macro-expansion coordinates.
