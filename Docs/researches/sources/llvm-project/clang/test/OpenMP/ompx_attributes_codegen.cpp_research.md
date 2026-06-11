# Research: sources/llvm-project/clang/test/OpenMP/ompx_attributes_codegen.cpp

Source group: `group-005892-9be7ac88ad59`
Grouped report: `Docs/researches/groups/group-005892-9be7ac88ad59_research.md`

## `sources/llvm-project/clang/test/OpenMP/ompx_attributes_codegen.cpp`
- Purpose: checks lowering of OpenMP extension clause `ompx_attribute(...)` into target kernel attributes for AMDGPU, NVPTX, and SPIR-V.
- Key configuration: multiple device triples and optional `-target-cpu gfx900`; host BC is generated first and reused for device compilation.
- Important symbols: `func` contains three target regions using `amdgpu_flat_work_group_size`, `launch_bounds`, and `amdgpu_waves_per_eu`; checks assert emitted kernel signatures and attribute strings like `omp_target_thread_limit` and `nvvm.maxntid`.
- Dependencies/integration: exercises pragma parsing, attribute filtering, offload kernel outlining, and target-specific IR attribute emission.
- Risks/study notes: comments admit cross-target reuse of AMD-style annotations is provisional; attribute spelling/value expectations are backend-sensitive.
