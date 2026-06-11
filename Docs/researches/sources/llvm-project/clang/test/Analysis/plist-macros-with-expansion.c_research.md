# Research: sources/llvm-project/clang/test/Analysis/plist-macros-with-expansion.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/plist-macros-with-expansion.c`
Purpose: single-TU regression for plist `macro_expansions` entries. Important symbol is recursive-looking macro `STRANGE_FN(path)` expanding to an undeclared two-arg function call; integration role is crash resistance plus exact expansion text capture for diagnostics.
