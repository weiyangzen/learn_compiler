# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qabs.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qabs.c`
- Purpose: Predicated saturating absolute-value coverage for signed integer vectors across `_z`, `_m`, and `_x` ACLE policy variants.
- Important symbols/configuration: Standard SVE2 harness; only signed types are present because the checked LLVM intrinsic is `sqabs`. Predicate policy is encoded by the inactive argument passed to the intrinsic: zero, explicit inactive, or `undef`.
- Dependencies/integration: Lowers to `llvm.aarch64.sve.sqabs.*`. For element widths narrower than `svbool_t`, the frontend inserts `convert.from.svbool` before the operation; 16/32/64-bit cases preserve the narrower predicate width in IR.
- Risks/study notes: This file is a strong reference for predication policy lowering in ACLE tests. The key study point is not arithmetic saturation itself, but how `_z/_m/_x` map to different inactive operands at LLVM IR level.
