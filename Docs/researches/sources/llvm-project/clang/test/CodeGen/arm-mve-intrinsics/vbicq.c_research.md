# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vbicq.c

Source group: `group-005742-d8fdda536ec5`
Grouped report: `Docs/researches/groups/group-005742-d8fdda536ec5_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vbicq.c`
Purpose: tests bit clear (`a & ~b`) lowering for integer and float vectors, including predicated `_m` and `_x` forms. Unpredicated checks expect complement-via-`xor` with all-ones followed by `and`; predicated checks use `llvm.arm.mve.bic.predicated.*`, with float paths implemented by bitcasting to integer vectors before and after the intrinsic. Dependencies are `<arm_mve.h>` and `pred.i2v.*`; as with `vandq.c`, float support is ABI-relevant because it depends on exact bit reinterpretation rather than FP semantics. Integration role: this file complements `vandq.c` by pinning down the frontend pattern for logical-not masking and ensuring predicated bic uses the dedicated MVE intrinsic family. Risks/study notes: it has the same naming inconsistency pattern as `vandq.c`: `test_vbicq_m_f32` is named like an `_m` test but the body calls `vbicq_x`/`vbicq_x_f32` and the check uses `undef`, so treat names here less authoritatively than the IR shape.
