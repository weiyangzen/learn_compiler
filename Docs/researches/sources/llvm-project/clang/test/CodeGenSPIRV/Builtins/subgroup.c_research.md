# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/subgroup.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/subgroup.c`
- Purpose: Tests subgroup builtin lowering across SYCL device C++ and OpenCL C for 32-bit and 64-bit SPIR targets.
- Important symbols/config: `__builtin_spirv_subgroup_ballot`, `__builtin_spirv_subgroup_shuffle`, `[[clang::sycl_external]]`, `int4`; checks `llvm.spv.subgroup.ballot` and `llvm.spv.wave.readlane.f32`.
- Dependencies/integration/risk: Cross-language/cross-triple coverage is the point. Risk is frontend divergence between SYCL and OpenCL modes or signature drift for subgroup intrinsics.
