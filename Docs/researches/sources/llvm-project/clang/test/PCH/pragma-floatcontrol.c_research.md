# Research: sources/llvm-project/clang/test/PCH/pragma-floatcontrol.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-floatcontrol.c`
Purpose: extensive state-machine test for `#pragma float_control` across PCH build/use. It covers `except/on`, push/pop behavior, interaction with strict FP options, and LLVM IR expectations for constrained intrinsics / fused operations; the macros `SET`, `PUSH`, and `PUSH_POP` select subcases. Integration role is serialized floating-point control stack and codegen flags.
