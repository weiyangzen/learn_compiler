# Research: sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/aarch64.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/aarch64.c`
Golden list test for AArch64 invalid `-target-cpu` / `-tune-cpu` notes. No code symbols; depends on target parser enumerating CPUs in exact order. Risk/study: backend CPU table churn will require updates.
