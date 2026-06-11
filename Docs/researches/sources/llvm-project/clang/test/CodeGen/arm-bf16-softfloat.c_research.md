# Research: sources/llvm-project/clang/test/CodeGen/arm-bf16-softfloat.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-softfloat.c`
Purpose: negative/positive diagnostic coverage for `__bf16` availability on ARM. It proves bf16 is rejected for `-mfloat-abi=soft`, `-mfpu=none`, and `+nofp` combinations even if `+bf16` is present, but accepted once `+fp` is enabled. The only symbol is `extern __bf16 var;`; risk is target-feature gating regressions or error text changes.
