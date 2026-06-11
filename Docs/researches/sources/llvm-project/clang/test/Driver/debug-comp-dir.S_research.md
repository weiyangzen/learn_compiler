# Research: sources/llvm-project/clang/test/Driver/debug-comp-dir.S

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/debug-comp-dir.S`
Purpose: checks `-g` causes driver to pass `-fdebug-compilation-dir` matching cwd for assembly inputs too. Role: debug provenance contract. Risk: cwd handling differs by file type and phase.
