# Research: sources/llvm-project/clang/test/Profile/c-linkage.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-linkage.c`
Purpose: checks profiling counter/data linkage for ordinary, weak, `main`, and internal static C functions. Important symbols are `foo`, `foo_weak`, `foo_internal`, and their expected `__profc_*`/`__profd_*` linkage classes (`private` vs `weak hidden`). Integration role: validates name mangling and visibility rules in frontend profiling emission. Risk/study note: any linkage refactor in IRGen can break this file without changing semantics.
