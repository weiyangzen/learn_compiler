# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_target_device_vla.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_target_device_vla.cpp`
Purpose: extensive AMDGCN codegen coverage for variable-length arrays inside target regions, including plain target, `teams distribute parallel for`, nested `parallel for`, and captured outer `N`. Important symbols are `foo1`–`foo4` and `main()`; checks validate shared-memory allocation (`__kmpc_alloc_shared`/`free_shared`), dynamic stack VLA allocation, wrapper generation for nested parallel regions, and correct captured argument packing. Dependencies are OpenMP offload outlining, shared-memory runtime hooks, VLA lowering, and nested parallel/distribute scheduling. Risk/study note: this is one of the most ABI-fragile tests in the set because it encodes outlined function signatures, capture layouts, and addrspace behavior.
