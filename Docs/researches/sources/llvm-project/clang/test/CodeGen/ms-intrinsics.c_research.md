# Research: sources/llvm-project/clang/test/CodeGen/ms-intrinsics.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-intrinsics.c`
Purpose: master CodeGen suite for MS intrinsics. It covers string ops (`__movs*`, `__stos*`), traps (`__ud2`, `__int2c`, `__fastfail`), return-address builtins, `BitScan`, pointer and integer `Interlocked*` families including 128-bit compare-exchange and x86 HLE forms, plus `__iso_volatile_*`. Integration role is central builtin lowering to LLVM intrinsics, atomics, or inline asm across many targets; risk is broad ABI/ordering breakage from wrong signatures, alignments, or asm encodings.
