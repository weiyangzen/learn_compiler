# Research: sources/llvm-project/clang/test/Sema/init-invalid-struct-array.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/init-invalid-struct-array.c`
Purpose: regression that invalid element types inside a struct should not crash designated array initialization diagnostics. Important symbols/config: `Unknown u` forces an earlier error, then `struct S s[] = {[0].i = 0, [1].i = 1, {}};`; integration role is initializer error-recovery robustness; risk/study note: “Should not crash” is the real goal.
