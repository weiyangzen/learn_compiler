# Research: sources/llvm-project/clang/test/Driver/openmp-offload-infer.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/openmp-offload-infer.c`
- Purpose: validates automatic offload target inference from `--offload-arch=` values.
- Important configuration: mixed `sm_52` and `gfx803/gfx908` should synthesize NVPTX and AMDGPU device compilations and bindings; invalid architecture like `skylake` should error unless explicit `-fopenmp-targets` is used; `-fno-openmp` disables offload.
- Dependencies/integration: cross-checks inferred target family, bindings, and linker-wrapper packaging.
- Risks/study notes: important for user-facing convenience behavior; failure diagnostics are part of the contract.
