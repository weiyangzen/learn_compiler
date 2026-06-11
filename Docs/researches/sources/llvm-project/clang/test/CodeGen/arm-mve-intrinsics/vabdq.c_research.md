# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vabdq.c

Source group: `group-005742-d8fdda536ec5`
Grouped report: `Docs/researches/groups/group-005742-d8fdda536ec5_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vabdq.c`
Purpose: covers vector absolute difference for integer and floating-point vectors, plus masked `_m` and “don’t-care inactive” `_x` forms. Important configuration is simple `mem2reg` lowering with polymorphic and typed entry points; the checks distinguish unpredicated `llvm.arm.mve.vabd.*` from predicated `llvm.arm.mve.abd.predicated.*`, including explicit inactive operands (`inactive` vs `undef`). Dependencies are `<arm_mve.h>` and `pred.i2v` mask materialization; the signedness/FP mode is carried as an intrinsic selector argument rather than by separate IR opcode families. Integration role: this file validates the frontend contract for inactive-lane semantics, which is one of the main observable differences between `_m` and `_x` ACLE forms. Risks/study notes: there is a visible naming anomaly in `test_vabdq_f32`, whose function name/comment say `f32` but the signature and check are `float16x8_t`/`v8f16` and the body calls `vabdq_f16`; that is likely intentional test debt or a typo worth treating cautiously when using this file as a naming reference.
