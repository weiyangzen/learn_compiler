# Research: sources/llvm-project/clang/test/DebugInfo/Generic/scope-file.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/scope-file.c`
Purpose: ensures a function emitted from a remapped file does not contaminate the next function’s scope/file association. Important symbols are `f1`, `f2`, and `# 2 "foo.c"`. Integration is subprogram/file scoping after file changes; risk is stale file state across functions.
