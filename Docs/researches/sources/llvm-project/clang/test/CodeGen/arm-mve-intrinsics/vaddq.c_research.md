# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vaddq.c

Source group: `group-005742-d8fdda536ec5`
Grouped report: `Docs/researches/groups/group-005742-d8fdda536ec5_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vaddq.c`
Purpose: tests vector add lowering for integer and floating-point types, scalar broadcast `_n` forms, masked `_m` forms with explicit inactive lanes, and `_x` forms with `undef` inactive lanes. Configuration is split between non-strict and strict FP modes: integer additions become plain `add`, non-strict FP becomes `fadd`, and strict FP becomes `llvm.arm.mve.vadd.*` with strict attributes; optimization uses `sroa`. Dependencies are `<arm_mve.h>`, `llvm.arm.mve.add.predicated.*`, `llvm.arm.mve.vadd.*`, and `pred.i2v.*`; scalar forms are lowered through explicit splat vectors before add/predicated-add. Integration role: this is a representative “baseline arithmetic” file showing Clang’s policy boundary between generic IR and target intrinsics, and between ACLE masked semantics `_m` vs `_x`. Risks/study notes: it is a good companion to `ternary.c` because together they show when strict FP forces target-specific intrinsics; for masked scalar forms, the explicit splat plus predicated call is the expected canonical shape.
