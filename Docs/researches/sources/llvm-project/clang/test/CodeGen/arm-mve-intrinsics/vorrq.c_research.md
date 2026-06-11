# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vorrq.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vorrq.c`
- Purpose: Tests bitwise OR intrinsics on integer and bitwise-float vectors, plus masked/undef forms.
- Important symbols/config: `vorrq_*`, `vorrq_m_*`, `vorrq_x_*`; integer unpredicated cases lower to plain `or`, float forms use `bitcast` to `i32` vectors then `or`.
- Dependencies: `<arm_mve.h>`, `+mve.fp`, `mem2reg`.
- Integration role: Checks that normal OR is not forced through target intrinsics when generic LLVM IR suffices, but predicated forms use `llvm.arm.mve.orr.predicated.*`.
- Risks: Same visible anomaly pattern as `vornq.c`: the last function is named `test_vorrq_m_f32`, but the body calls `vorrq_x` / `vorrq_x_f32`, and the check uses `undef`. That mismatch should be treated as a likely test-generation defect.
- Study notes: The float coverage here is really “bitwise OR on float storage,” not arithmetic FP behavior.
