# Research: sources/llvm-project/clang/test/CodeGen/arm-cde-gpr.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cde-gpr.c`
Purpose: tests Arm CDE general-purpose-register intrinsics from `<arm_cde.h>`. Important symbols are `__arm_cx{1,2,3}{,a,d,da}`; 64-bit forms lower through `{ i32, i32 }` LLVM intrinsic returns that are manually reassembled with shifts/or, while accumulator forms split incoming `uint64_t` into low/high halves. Integration is with `llvm.arm.cde.cx*`; risk is operand ordering mistakes or bad 64-bit pack/unpack logic.
