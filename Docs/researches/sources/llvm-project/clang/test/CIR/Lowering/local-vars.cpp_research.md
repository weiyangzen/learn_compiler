# Research: sources/llvm-project/clang/test/CIR/Lowering/local-vars.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/Lowering/local-vars.cpp`
Purpose: checks lowering of initialized and uninitialized local scalar variables across integer, floating, and bool types. Important symbols: `test` and locals `i/l/f/d/b1/b2/...`. Dependencies/integration: validates stack allocation types, alignments, and literal stores. Risks/study notes: comment records a known alignment issue for i64 stores, so failures here may distinguish expected debt from new regressions.
