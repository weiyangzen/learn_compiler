# Research: sources/llvm-project/clang/test/Sema/no-warn-unused-const-variables.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/no-warn-unused-const-variables.c`
- Purpose: confirms `-Wunused-const-variable` does not warn for a header-scope `static const` array in header mode.
- Key symbols: `static const int unused[] = { ... };`
- Integration/risk/study: warning-policy regression for headers and internal linkage constants.
