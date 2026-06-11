# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/align-systemz.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/align-systemz.c`
Purpose: Verifies default and explicit global alignment rules for SystemZ, including incomplete types and `__int128`. Important symbols are globals `c`, `s`, `ec`, `es`, `VarNoAl`, `VarExplAl*`, `Obj_I128`, `GlobI128`, and the packed/aligned `struct arg` used in `test()`. Integration role is ABI-driven global/object layout and coerced-argument load alignment. Risk/study note: the file checks frontend-emitted alignments only; downstream linker/assembler behavior is not covered.
