# Research: sources/llvm-project/clang/test/Frontend/macros.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/macros.c`
Purpose: two small regressions: macro-substituted empty token arithmetic in an array bound, and no unused-result warning for a statement-expression `memset` macro. Integration is preprocessor plus diagnostics.
