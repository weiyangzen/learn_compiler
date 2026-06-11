# Research: sources/llvm-project/clang/test/CodeGen/ext-vector.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ext-vector.c`
Purpose: comprehensive ext-vector feature test for literals, swizzles, splats, scalar/vector arithmetic, comparisons, ternaries, rgba naming, and extraction/insertion. Types `float4`, `float2`, `int4`, `uint4`, `char16`, `float16` and functions `test1`-`test17`, `test_rgba` form the coverage surface; risk is incorrect `shufflevector`, signed/unsigned comparison, or scalar broadcast lowering.
