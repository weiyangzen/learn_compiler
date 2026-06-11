# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vabavq.c

Source group: `group-005742-d8fdda536ec5`
Grouped report: `Docs/researches/groups/group-005742-d8fdda536ec5_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vabavq.c`
Purpose: tests vector absolute-difference-and-accumulate reduction intrinsics for signed and unsigned element types, plus predicated `_p` reductions. The `RUN:` setup uses `+mve.fp` even though the covered ops are integer reductions; checks expect `opt -passes=mem2reg` output and compare polymorphic vs suffixed APIs. Dependencies are `<arm_mve.h>`, `llvm.arm.mve.vabav.*`, and `llvm.arm.mve.pred.i2v.*`; the first intrinsic argument encodes signedness (`0` signed, `1` unsigned), and the scalar accumulator is threaded through the intrinsic rather than added afterward. Integration role: this is a focused lowering test for reduction-style ACLE intrinsics where the result is scalar, not vector, and where predication must shrink the active lanes before accumulation. Risks/study notes: because signed and unsigned forms share the same intrinsic family with a mode flag, this file is useful for spotting regressions where overload resolution or signedness tagging flips without a type error.
