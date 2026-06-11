# Research: sources/llvm-project/clang/test/Sema/floating-point-compare.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/floating-point-compare.c`
`-Wfloat-equal` diagnostic test for equality/inequality on floats and tautological literal comparisons. `f1`-`f5` cover normal warnings and the exact-zero/infinity exceptions; the `tautological_FP_compare*` functions pin cases where a double literal cannot equal a float value. Integration role is diagnostic precision around FP comparators.
