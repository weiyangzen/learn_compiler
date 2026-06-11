# Research: sources/llvm-project/clang/test/CIR/Lowering/func-simple.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/Lowering/func-simple.cpp`
Purpose: simple function lowering coverage from CIR to LLVM for multiple return types and nested scope returns. Important symbols: `empty`, `voidret`, `intfunc`, `scopes`, `longfunc`, `unsignedfunc`, `ullfunc`, `boolfunc`. Dependencies/integration: validates return-slot lowering and dead-unreachable/trap handling after nested early return. Risks/study notes: `boolfunc` shows the current i8 storage plus trunc-to-i1 convention.
