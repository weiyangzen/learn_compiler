# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_lane.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_lane.cpp`
- Purpose: tests lane-index diagnostics for SVE lane intrinsics.
- Key symbols/config: same overloaded/non-overloaded macro pattern as other ACLE tests.
- Coverage: `svmla_lane`, `svmul_lane`, `svcmla_lane`, and `svdot_lane` across F16/F32/F64 and integer dot-product forms with expected bounds `[0,7]`, `[0,3]`, or `[0,1]`.
- Integration role: isolates lane-immediate validation from broader intrinsic coverage.
- Risks/study notes: rotation argument validation for `svcmla_lane` is not here; that is split into the rotation-specific file.
