# Research: sources/llvm-project/clang/test/OpenMP/thread_limit_nvptx.c

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/thread_limit_nvptx.c`
- Purpose: NVPTX counterpart to the GPU thread-limit test, checking emitted `"nvvm.maxntid"` attributes for default, explicit `thread_limit`, and `launch_bounds`/`num_threads` combinations.
- Important symbols/config: `foo(int N)` with four kernels; same host-bitcode + device-IR flow, and a second run with `-openmp-ir-builder-use-default-max-threads=false`.
- Dependencies/integration: ensures OpenMP device lowering for NVPTX translates high-level team/thread constraints into CUDA backend kernel attributes and omits default maxntid when the IR-builder default is disabled.
- Risks/study notes: this is narrower than the AMDGPU/SPIR-V test but equally backend-sensitive; failures usually indicate changed policy in default thread-limit selection or precedence between `thread_limit`, `num_threads`, and launch-bounds metadata.
