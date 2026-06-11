# Research: sources/llvm-project/clang/test/Parser/warn-misleading-indentation-fix.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/warn-misleading-indentation-fix.cpp`
- Purpose: regression that `-Wmisleading-indentation` does not crash on a one-line `for` with an empty body.
- Key details: no `-verify`; the file is intentionally minimal and line-sensitive.
- Integration/risk/study notes: crash-prevention only.
