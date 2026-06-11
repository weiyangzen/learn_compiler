# Research: sources/llvm-project/clang/test/CIR/Lowering/hello.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/Lowering/hello.c`
Purpose: smoke test that plain global ints survive CIR-to-LLVM lowering unchanged. Important symbols: globals `a` and `b`. Dependencies/integration: minimal end-to-end lowering sanity. Risks/study notes: intentionally tiny baseline useful when debugging larger lowering regressions.
