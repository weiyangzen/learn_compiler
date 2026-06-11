# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_bf16.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_bf16.cpp`
- Purpose: feature-gating test for SVE/SME BF16 intrinsics, including a positive path with `target("bf16")` and negative diagnostics without BF16.
- Key symbols/config: dual `RUN` lines for `+sve` and `+sme`; `MODE_ATTR` becomes `__arm_streaming` under SME; positive cases cover `svbfdot*`, `svbfmlalb*`, `svbfmlalt*`, BF16 conversions, and `svcvtnt_*`.
- Integration role: verifies Clang accepts the same ACLE surface when either `(sve,bf16)` or `(sme,bf16)` is active and diagnoses otherwise.
- Risks/study notes: `svcvtnt_bf16_f32_x` is noted as a macro expanding to `_m`, so failures pin to the underlying builtin name.
