# Research: sources/llvm-project/clang/test/SemaCXX/warn-literal-conversion.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-literal-conversion.cpp`
Purpose: targeted `-Wliteral-conversion` coverage for literal float/double to integer/bool narrowing and overflow. It distinguishes literals from const variables and arithmetic expressions, so the integration point is literal-origin tracking in conversion diagnostics; risk is exact pretty-printing of folded numeric values.
