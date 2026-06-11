# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mls.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mls.c`
- Purpose: tests floating-point SME2 multiply-subtract lowering for `svmls` on `f32` and `f64`.
- Important symbols/config: `SVE_ACLE_FUNC` supports overloaded/non-overloaded forms; RUN lines add `+sme-f64f64` and check C/C++ frontends plus overloaded spelling. Wrappers use `svmls_za32/_za64`, `_single`, and `_lane`.
- Dependencies: `<arm_sme.h>` and LLVM intrinsics `llvm.aarch64.sme.fmls.*` for `vg1x2` and `vg1x4` groupings.
- Integration role: covers three call shapes per element type: multi/multi, multi/single, and multi/indexed lane. Fixed lane indices are `3` for `f32` and `1` for `f64`.
- Risks: narrower coverage than `mlall.c`; only subtract forms are present, so complementary add behavior must be covered elsewhere. Since all checks are direct wrappers, any frontend type-coercion regression would likely surface here first.
- Study notes: the mapping is straightforward: `za32` uses `nxv4f32`, `za64` uses `nxv2f64`, and vector grouping only changes the `.vg1xN` suffix and coerced aggregate arguments.
