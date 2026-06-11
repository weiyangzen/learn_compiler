# Research: sources/llvm-project/clang/test/Frontend/system-header-prefix.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/system-header-prefix.c`
Purpose: checks `--system-header-prefix` and `--no-system-header-prefix` precedence. Integration is header-classification-based warning suppression; study note is that `libs/mylib/` is deliberately exempted from the broader `libs/` suppression.
