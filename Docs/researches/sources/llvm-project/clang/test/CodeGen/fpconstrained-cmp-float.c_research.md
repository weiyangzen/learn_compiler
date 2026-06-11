# Research: sources/llvm-project/clang/test/CodeGen/fpconstrained-cmp-float.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fpconstrained-cmp-float.c`
Purpose: same compare-matrix as the previous file, but for `float`. Symbols mirror the `double` file and validate `llvm.experimental.constrained.fcmp.f32` / `fcmps.f32` selection. Dependencies and integration role are identical, but this file separately guards type-specific intrinsic overloading and front-end builtin mapping. Study note: together, the float and double variants catch accidental type-generalized regressions.
