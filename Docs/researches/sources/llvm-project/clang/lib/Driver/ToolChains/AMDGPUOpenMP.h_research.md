# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPUOpenMP.h

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPUOpenMP.h`
- Purpose: declaration of the OpenMP AMDGPU toolchain wrapper around `ROCMToolChain`.
- Important symbols/config:
  - Overrides `getAuxTriple` to expose the host triple.
  - Overrides translation, target/warning/include/stdlib/MSVC-version hooks, plus `getDeviceLibs`.
  - Stores `const ToolChain &HostTC` as the central delegation target.
- Dependencies: `ROCMToolChain`, generic `ToolChain`.
- Integration role: formalizes the “device toolchain backed by host policy” model used in `AMDGPUOpenMP.cpp`.
- Risks: the lifetime of `HostTC` is external; this class assumes it remains valid for the device toolchain’s use.
- Study notes: the header makes the delegation pattern explicit; most overrides exist to bounce host-facing behavior back to `HostTC`.
