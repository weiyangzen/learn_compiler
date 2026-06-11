# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vornq.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vornq.c`
- Purpose: Tests bitwise OR-NOT intrinsics across integer and bitwise-on-float forms, including masked/undef predication.
- Important symbols/config: `vornq_*`, `vornq_m_*`, `vornq_x_*`; unpredicated lowering is `xor` with all-ones then `or`, while predicated forms call `llvm.arm.mve.orn.predicated.*`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Verifies that float forms are treated as bitwise operations via `bitcast` to integer vectors rather than numeric FP ops.
- Risks: Visible anomaly: the final function is named `test_vornq_m_f32` but the body calls `vornq_x` / `vornq_x_f32`, and the check uses `undef` inactive semantics, so the test name and implementation disagree. That looks like a generated test bug or misnamed function.
- Study notes: Float variants are pure bit-pattern transforms. For predicated forms, compare the inactive operand: integer `_m` uses `inactive`, `_x` uses `undef`; the suspicious final FP case follows `_x` semantics despite the `_m_` name.
