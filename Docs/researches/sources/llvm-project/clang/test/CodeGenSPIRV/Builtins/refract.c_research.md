# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/refract.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/refract.c`
- Purpose: CodeGenSPIRV regression test for `__builtin_spirv_refract` on scalar/vector `half` and `float`.
- Important symbols/config: `half`, `half2/3/4`, `float2/3/4`; `%clang_cc1 -O1 -triple spirv-pc-vulkan-compute -fnative-half-type`; `FileCheck` expects `llvm.spv.refract.{f16,f32,...}` intrinsics with scalar `eta`.
- Dependencies/integration/risk: Tied to SPIR-V builtin lowering and vector type spelling. Main risk is mismatched intrinsic suffixes or accidental scalar/vector ABI changes, especially for native half support.
