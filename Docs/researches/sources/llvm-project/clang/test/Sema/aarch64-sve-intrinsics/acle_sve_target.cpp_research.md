# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_target.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_target.cpp`
- Purpose: positive test that per-function target attributes unlock the right SVE/SVE2-family intrinsics even when TU defaults only include Neon.
- Key symbols/config: `RUN` uses `-target-feature +neon`; functions are individually annotated with `target("sve")`, `target("sve,bf16")`, `target("sve2")`, and `target("sve2-sha3")`.
- Coverage: `svzip2`, `svbfdot_n_f32`, `svlogb_f16_z`, and `svrax1_s64`.
- Integration role: validates target multiversioning-style attribute gating for ACLE builtins.
- Risks/study notes: despite the name `test_f16`, the interesting part is that `svlogb_f16_z` is accepted under `sve2`; no negative cases here.
