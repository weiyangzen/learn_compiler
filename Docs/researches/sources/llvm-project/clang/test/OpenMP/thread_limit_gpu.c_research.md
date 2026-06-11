# Research: sources/llvm-project/clang/test/OpenMP/thread_limit_gpu.c

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/thread_limit_gpu.c`
- Purpose: target-device codegen test that `thread_limit`, `num_threads`, and `ompx_attribute(launch_bounds(...))` become backend-specific kernel attributes for AMDGPU and SPIR-V.
- Important symbols/config: `foo(int N)` with five `target teams distribute parallel for simd` kernels; host bitcode is emitted first, then target-device IR is checked with and without `-openmp-ir-builder-use-default-max-threads=false`.
- Dependencies/integration: validates host/device compilation handoff via `-fopenmp-host-ir-file-path`, generated offloading kernel names, and mapping from OpenMP/runtime defaults to `"amdgpu-flat-work-group-size"`, `"amdgpu-max-num-workgroups"`, `"omp_target_thread_limit"`, and `"omp_target_num_teams"`.
- Risks/study notes: backend-specific attribute policy is the core contract; the flag-controlled default-thread-limit suppression is especially important because it distinguishes explicit user constraints from IR-builder defaults.
