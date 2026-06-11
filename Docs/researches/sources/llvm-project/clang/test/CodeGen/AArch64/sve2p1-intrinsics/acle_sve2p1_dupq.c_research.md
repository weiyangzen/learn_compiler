# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_dupq.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_dupq.c`
Purpose: validates `svdup_laneq_*` across many scalar/vector element types, including `bf16` and `mfloat8`. Important symbols are `ATTR` and the simpler 2-part `SVE_ACLE_FUNC`; each function checks that a specific lane immediate lowers to `llvm.aarch64.sve.dup.laneq.*` with the right vector element shape. Dependencies are `arm_sve.h`, SVE2.1/SME2.1 feature mixes, and `update_cc_test_checks.py` version-2 formatting. Integration role is frontend coverage for lane broadcast operations on full quad-width vectors, including less common element types. Risks: lane bounds vary by element width, `mfloat8` reuses `i8` IR representation, and streaming compatibility must remain consistent. Study note: the file is essentially a type matrix for one builtin family.
