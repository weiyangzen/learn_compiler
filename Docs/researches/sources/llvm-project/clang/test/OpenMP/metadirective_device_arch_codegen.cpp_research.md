# Research: sources/llvm-project/clang/test/OpenMP/metadirective_device_arch_codegen.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_arch_codegen.cpp`
- Purpose: target-device codegen test for `metadirective` selection by `device={arch(...)}` on AMDGPU and SPIR-V targets.
- Important symbols/config: two-stage host/device compilation via `-emit-llvm-bc` host IR and `-fopenmp-is-target-device`; `GPU` macro resolves to `"amdgcn"` or `"spirv64"` based on `__AMDGPU__`. `metadirective1` expects `teams distribute parallel for` lowering inside `target`.
- Dependencies/integration/risk: depends on offloading pipeline, target triples, and OpenMP device lowering. `FileCheck` explicitly rejects fallback `__kmpc_parallel_60` at the first outlined level, so it tightly guards arch-based directive resolution.
