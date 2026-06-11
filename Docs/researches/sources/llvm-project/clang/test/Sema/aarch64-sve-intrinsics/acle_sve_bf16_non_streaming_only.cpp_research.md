# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_bf16_non_streaming_only.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_bf16_non_streaming_only.cpp`
- Purpose: enforces that `svbfmmla_f32` is both BF16-gated and restricted to non-streaming mode.
- Key symbols/config: positive non-streaming function uses `target("bf16")`; negative cases omit BF16 or use `target("sme,bf16")` plus `__arm_streaming`.
- Integration role: distinguishes ordinary feature gating from call-context restrictions in the ACLE frontend.
- Risks/study notes: useful for studying intrinsics that are available for a target but still illegal in streaming mode.
