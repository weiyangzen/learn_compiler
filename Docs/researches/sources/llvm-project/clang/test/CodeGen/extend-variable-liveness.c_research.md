# Research: sources/llvm-project/clang/test/CodeGen/extend-variable-liveness.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/extend-variable-liveness.c`
Purpose: baseline fake-use placement test at lexical block ends and function exit. Globals `glob_i/glob_c/glob_f` and `foo(int)` cover nested scopes; risk is emitting fake uses too early/late, which affects debug/live-range quality.
