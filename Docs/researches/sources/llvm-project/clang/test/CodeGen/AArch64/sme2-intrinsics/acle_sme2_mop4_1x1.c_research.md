# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_1x1.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_1x1.c`
- Purpose: verifies SME MOP4 `1x1` lowering for accumulate (`mop4a`) and subtract (`mop4s`) across integer, mixed-sign, `f16`, `bf16`, `f32`, and `f64` forms.
- Important symbols/config: uses `SME_ACLE_FUNC` keyed by `SME_OVERLOADED_FORMS`; RUN lines require `+sme-mop4` plus feature flags for `f16`, `bf16`, `f64`, and integer widening support. All calls use immediate selector `1`.
- Dependencies: `<arm_sme.h>` and many LLVM MOP4 intrinsics, including `smop4*`, `umop4*`, `sumop4*`, `usmop4*`, and floating `mop4*`, with both `.wide.1x1` and non-wide `.1x1` encodings.
- Integration role: checks type-driven dispatch across ZA destinations: widened integer/half/bfloat cases use `za32`/`za64` wide intrinsics, while native `za16`/`za32`/`za64` float forms use non-wide variants.
- Risks: mixed-sign routing is easy to break because it switches intrinsic family (`sumop4*`, `usmop4*`) without changing the visible ACLE naming pattern much. The file is also sensitive to feature-gating mistakes because several extensions are combined.
- Study notes: compare suffixes carefully: `.wide` appears for widening accumulation paths, while plain `.1x1` covers native-precision floating and bf16/f16 non-wide forms.
