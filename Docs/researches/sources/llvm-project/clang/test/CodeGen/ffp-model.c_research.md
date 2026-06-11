# Research: sources/llvm-project/clang/test/CodeGen/ffp-model.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ffp-model.c`
Purpose: broader FP-model matrix, including vectors and matrix types under `-ffp-model={fast,aggressive,precise,strict}` and `-fenable-matrix`. Functions `mymuladd`, `my_vec_muladd`, `my_m21_muladd`, `my_m22_muladd` verify scalar/vector/matrix paths receive the same policy lowering.
