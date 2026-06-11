# Research: sources/llvm-project/clang/test/CodeGen/func-attr.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/func-attr.c`
Purpose: checks IR function attributes and argument `nofpclass` constraints under different unsafe/fast FP flag combinations. The only symbol is `foo(float a, float b)`, with checks on parameter annotations and function attrs like `"no-signed-zeros-fp-math"` and `"no-trapping-math"`. Dependencies are command-line option mapping into function attributes. Risk is overconstraining parameters only under some fast-math combinations, especially `-ffast-math` versus `-funsafe-math-optimizations`.
