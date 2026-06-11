# Research: sources/llvm-project/clang/test/CodeGen/AArch64/mops.c

Source group: `group-005106-2229b1e8f664`
Grouped report: `Docs/researches/groups/group-005106-2229b1e8f664_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/mops.c`
- Purpose: validates Arm MOPS memory-tagging builtin availability and lowering, including positive and negative feature-gating cases.
- Important symbols/configuration: functions `bzero_{0,1,10,10000,n}` and `memset_{0,1,10,10000,n}` all call `__arm_mops_memset_tag`; run lines toggle `+mops` and `+mte`.
- Dependencies: includes `<arm_acle.h>` and `<stddef.h>`; success path checks for `@llvm.aarch64.mops.memset.tag`; failure path checks the diagnostic text requiring `mte,mops`.
- Integration role: ensures ACLE builtin exposure is gated on the combined architectural features and that accepted calls lower to the dedicated LLVM intrinsic.
- Risks: diagnostic wording is part of the test surface, so any message edit breaks `CHECK-NOMOPS`; positive checks are intentionally shallow and only assert intrinsic presence.
- Study notes: this file is about feature validation more than IR shape. The range of constant sizes plus variable `size_t` input shows the builtin accepts both compile-time and runtime lengths without separate overloads.
