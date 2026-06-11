# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cvt-bfloat.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cvt-bfloat.c`
- Purpose: tests `svcvt_bf16_f32_{x,z,m}` under `+bf16`, verifying conversion from `svfloat32_t` to `svbfloat16_t` with all three inactive-lane policies.
- Important symbols/config: requires both `+sve` and `+bf16`; `MODE_ATTR` supports SME streaming; `SVE_ACLE_FUNC` covers overloaded spellings; IR uses `llvm.aarch64.sve.fcvt.bf16f32.v2`.
- Integration, dependencies, risks, study notes: predicate input is narrowed to `nxv4i1`, result is `<vscale x 8 x bfloat>`, and `_x/_z/_m` map to `undef`/`zeroinitializer`/explicit inactive respectively; main risk is feature-gating drift or mishandling of the different source and destination lane counts in the bf16 conversion path.
