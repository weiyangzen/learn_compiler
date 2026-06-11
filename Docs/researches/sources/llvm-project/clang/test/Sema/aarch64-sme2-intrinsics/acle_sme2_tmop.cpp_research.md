# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_tmop.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2-intrinsics/acle_sme2_tmop.cpp`
- Purpose: negative diagnostics for SME2 TMOP lane intrinsics, covering both feature requirements and immediate ranges.
- Key symbols/config: `RUN` enables `+sme +sme2` but omits `sme-tmop` and optional subfeatures like `sme-f16f16`, `sme-b16b16`, `sme-f8f16`, `sme-f8f32`; uses `fpm_t` and `svmfloat8*_t`.
- Coverage: `svtmopa_lane_*` variants for signed/unsigned integer, F16/F32/BF16, and MF8+FPM forms; tests both lane index and ZA tile index.
- Integration role: exercises Clang’s feature matrix for newer matrix/tile multiply intrinsics, not just generic SME2 enablement.
- Risks/study notes: tile range differs by accumulator width (`za16` uses `[0,1]`, many `za32` forms use `[0,3]`); this file is a good map of per-intrinsic feature bundles.
