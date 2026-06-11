# Research: sources/llvm-project/clang/test/Sema/aarch64-sme2p2-instrinsics/acle_sme2p2_fp8_imm.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme2p2-instrinsics/acle_sme2p2_fp8_imm.cpp`
- Purpose: SME2.2 FP8 MOP4 immediate-range diagnostics.
- Key symbols/config: `RUN` enables `+sme +sme2p2 +sme-mop4 +sme-f8f32 +sme-f8f16`; tests `svmop4a_*_mf8_mf8_fpm` across 1x1/1x2/2x1/2x2 shapes.
- Dependencies: `<arm_sme.h>`, `svmfloat8_t`, `svmfloat8x2_t`, `fpm_t`.
- Integration role: ensures FP8 MOP4 ACLE entries are wired with correct ZA tile bounds for `za16` (`[0,1]`) and `za32` (`[0,3]`).
- Risks/study notes: only additive `mop4a` forms appear; subtractive or feature-negative coverage must live elsewhere.
