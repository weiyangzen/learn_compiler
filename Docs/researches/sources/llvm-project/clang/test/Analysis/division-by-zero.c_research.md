# Research: sources/llvm-project/clang/test/Analysis/division-by-zero.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/division-by-zero.c`
Pure no-crash test. Even when analyzed under `unix.Malloc` instead of the divide-by-zero checker, code containing `1 / a` on a possible zero path must not crash the analyzer.
