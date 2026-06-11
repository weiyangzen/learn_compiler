# Research: sources/llvm-project/clang/test/Parser/ms-seh.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ms-seh.c`
- Purpose: parses Microsoft SEH constructs `__try`, `__except`, and `__finally`, focusing on missing-block diagnostics.
- Key details: `f`, `g`, and `h` ensure bodies must be compound statements and that a `__try` must be followed by either `__except` or `__finally`.
- Integration/risk/study notes: parser must treat SEH as statement syntax, not ordinary identifiers/attributes.
