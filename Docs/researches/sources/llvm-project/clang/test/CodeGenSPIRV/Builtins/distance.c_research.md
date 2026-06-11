# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/distance.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/distance.c`
- Purpose: tests SPIR-V distance builtin lowering for float vectors.
- Key items: `float2/3/4`, `test_distance_float*`, checks `@llvm.spv.distance.v*f32`.
- Role/risk/study: vector-width overload coverage only; no scalar form present in this file.
