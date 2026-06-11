# Research: sources/llvm-project/clang/test/CodeGenCXX/matrix-type-indexing.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/matrix-type-indexing.cpp`
Validates matrix element indexing codegen for `fx2x3_t` in both explicit column-major mode and default mode, checking that `M[row][col]` linearizes as `col * rows + row` and lowers to `extractelement` from `<6 x float>`. Important symbols are `binaryOpMatrixSubscriptExpr`, `returnMatrixSubscriptExpr`, global `Out`, and the `RUN` lines; the study point is that indexing semantics are asserted directly in IR arithmetic, so any layout-policy regression would surface here immediately.
