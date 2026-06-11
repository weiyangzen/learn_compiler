# Research: sources/llvm-project/clang/test/Driver/global-isel.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/global-isel.c`
Purpose: exercises `-fglobal-isel` / `-fexperimental-isel` aliases, warning policy, and target/optimization-level specific abort behavior. Important checks: `-mllvm -global-isel=1/0`, incomplete-support warnings on AArch64 at higher opt levels and on x86_64, and optional warning suppression via `-Wno-global-isel`. Study note: shows that enablement and “abort on fallback” are separate driver decisions.
