# Research: sources/llvm-project/clang/test/OpenMP/metadirective_device_isa_codegen_amdgcn.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_isa_codegen_amdgcn.cpp`
- Purpose: target-offload codegen test for AMDGPU `device={isa(...)}` selection inside `omp target`.
- Important symbols/config: guarded by `REQUIRES: amdgpu-registered-target`; `amdgcn_device_isa_selected` uses `isa("dpp")` and should emit `__kmpc_parallel_60`; `amdgcn_device_isa_not_selected` uses unsupported traits and should emit `__kmpc_single`.
- Dependencies/integration/risk: exercises host/device compilation handoff and AMDGPU feature matching. Good for studying feature-sensitive metadirective evaluation on devices; sensitive to target feature database changes.
