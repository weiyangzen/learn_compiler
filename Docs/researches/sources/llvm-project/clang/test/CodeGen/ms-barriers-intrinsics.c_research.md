# Research: sources/llvm-project/clang/test/CodeGen/ms-barriers-intrinsics.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-barriers-intrinsics.c`
Purpose: tests MS barrier intrinsics from `<intrin.h>`. `_ReadWriteBarrier`, `_ReadBarrier`, and `_WriteBarrier` must become single-thread `seq_cst` fences; x64 `__faststorefence` must become a full `seq_cst` fence. Integration role is builtin lowering; risk is emitting fences with the wrong scope or strength.
