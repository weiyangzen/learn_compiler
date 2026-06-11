# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/bf16-getset.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/bf16-getset.c`
- Purpose: BF16-specific get/set/dup lane coverage, with both LLVM IR and ClangIR (`CIR`) expectations.
- Configuration: uses `%clang_cc1_cg_arm64_neon -target-feature +bf16`; some RUN lines emit LLVM IR from CIR and others emit CIR directly.
- Important symbols: `test_vduph_*`, `test_vdup*_bf16`, `test_vget_{high,low,lane}*_bf16`; checks cover `extractelement`, `shufflevector`, and explicit vector construction.
- Dependencies: `<arm_neon.h>`, BF16 target support, and dual-path checking infrastructure (`ALL`, `LLVM`, `CIR` prefixes).
- Integration role: validates consistency between the traditional CodeGen path and ClangIR lowering for BF16 lane duplication/extraction/splitting intrinsics.
- Risks: dual-backend tests are more maintenance-heavy; comments already encode expected CIR operations, so CIR lowering changes can break many assertions at once.
- Study notes: this file is a good reference for how newer element types are added to the NEON test suite with parallel LLVM/CIR coverage.
