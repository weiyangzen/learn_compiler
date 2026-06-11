# Research: sources/llvm-project/clang/test/FixIt/no-macro-fixit.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/no-macro-fixit.c`
Purpose: ensures warning notes in macro-expanded assignment-in-condition cases are not auto-applied. Symbols/config: `va_arg` macro, assignment inside `while`. Deps/integration: macro expansion + warning notes. Risks/study: macro-origin edits are intentionally avoided.
