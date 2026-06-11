# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_streaming_only_sme_AND_sme2_AND_sve-bfscale.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_streaming_only_sme_AND_sme2_AND_sve-bfscale.c`
Purpose: streaming-only guard test for BF16 multiply/scale builtins with `+sve-bfscale`. Key calls are `svmul*` and `svscale*` over `svbfloat16x2_t/x4_t` and `svint16_t/x2_t/x4_t`. Integration role: verifies the frontend rejects these names outside `__arm_streaming` even when target features are otherwise present; risk is mostly omission of overload variants rather than logic complexity.
