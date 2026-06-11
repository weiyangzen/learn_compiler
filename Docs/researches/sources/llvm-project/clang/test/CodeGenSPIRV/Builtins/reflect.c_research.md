# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/reflect.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/reflect.c`
- Purpose: tests SPIR-V `reflect` lowering for float vectors.
- Key items: `test_reflect_float2/3/4`, checks `@llvm.spv.reflect.v*f32`.
- Role/risk/study: simple vector overload coverage, complementary to `distance`/`length`.
