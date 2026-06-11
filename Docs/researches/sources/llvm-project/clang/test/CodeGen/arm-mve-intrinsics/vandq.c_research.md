# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vandq.c

Source group: `group-005742-d8fdda536ec5`
Grouped report: `Docs/researches/groups/group-005742-d8fdda536ec5_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vandq.c`
Purpose: verifies bitwise AND lowering across integer and floating-point vector types, including masked `_m` and `_x` semantics. The file checks plain integer `and`, float bitwise ops via bitcast-to-integer/`and`/bitcast-back, and predicated lowering through `llvm.arm.mve.and.predicated.*` with either an explicit inactive vector or `undef`. Dependencies are `<arm_mve.h>` and `pred.i2v.*`; the FP coverage matters because ACLE exposes logical ops on vector floats as bitwise reinterpretations, not arithmetic operations. Integration role: this is a backend contract test for a simple but type-sensitive builtin family, especially around float bitcasting and inactive-lane handling. Risks/study notes: the last test is visibly inconsistent: `test_vandq_m_f32` actually exercises `vandq_x`/`vandq_x_f32` behavior and checks `undef` inactive lanes, so the function name/comment use `_m_` while the body and IR correspond to `_x_`.
