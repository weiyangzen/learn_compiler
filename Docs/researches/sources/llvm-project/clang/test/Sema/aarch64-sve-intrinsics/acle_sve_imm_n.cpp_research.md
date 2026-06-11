# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_n.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_sve_imm_n.cpp`
- Purpose: negative tests for immediates in `_n_` scalar-immediate SVE forms and scalar saturating inc/dec builtins.
- Key symbols/config: overloaded/non-overloaded macro setup; functions group ranges `[1,8]`, `[1,16]`, `[1,32]`, `[1,64]`.
- Coverage: `svasrd_n_*_{x,z,m}` plus many `svqdec*`/`svqinc*` and `_pat` variants over signed/unsigned 32- and 64-bit scalar forms.
- Integration role: validates the frontend’s scalar-immediate constraints, distinct from vector/lane immediates.
- Risks/study notes: dense repetition makes it useful as a reference for legal shift-count and saturation-step ranges.
