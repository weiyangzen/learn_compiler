# Research: sources/llvm-project/clang/test/CodeGen/arm-vector-align.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-vector-align.c`
Purpose: checks that source-level pointer alignment is propagated into NEON load/store intrinsics and that truly unaligned accesses stay unaligned. `t1` uses an `aligned(16)` typedef so `vld1q_f32`/`vst1q_f32` should carry alignment `16`, while `t2` uses `char *` so the resulting scalar memory ops remain `align 1`.

Dependencies/integration: requires `arm-registered-target`, soft-float Thumbv7 Darwin configuration, and `<arm_neon.h>`. Risk/study note: this guards an easy optimization/codegen bug where frontends over- or under-communicate alignment to target intrinsics.
