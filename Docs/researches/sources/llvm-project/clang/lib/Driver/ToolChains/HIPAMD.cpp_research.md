# Research: sources/llvm-project/clang/lib/Driver/ToolChains/HIPAMD.cpp

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/HIPAMD.cpp`
- Purpose: implements HIP device linking and HIP AMD/SPIR-V toolchains for AMDGPU offloading.
- Important symbols/configuration: `AMDGCN::Linker` has three paths: `constructLLVMLinkCommand` for bitcode-only output, `constructLldCommand` for AMDGPU code-object linking via `lld`, and `constructLinkAndEmitSpirvCommand` for SPIR-V output. The LLD path sets AMDGPU-specific plugin options, emits target features as `-plugin-opt=-mattr=...`, handles ThinLTO import workarounds, forwards `-mllvm` and `-Xoffload_linker`, and uses `--whole-archive` around static device libs to avoid dropped device globals. `HIPAMDToolChain::addClangTargetOptions` adds device mode, internalization for non-RDC, optional hipstdpar enablement, hidden visibility by default, SPIR-V-specific bitcode/optimization behavior, and builtin/device bitcode linkage.
- Dependencies/integration: builds on `ROCMToolChain`, delegates many host behaviors to `HostTC`, uses HIP/AMDGPU/SPIR-V utility helpers, ROCm installation discovery, and common LTO/linker helpers. `getDeviceLibs` resolves ROCm device libraries from command-line paths, environment paths, ROCm installation state, and optional instrument libraries.
- Risks/study notes: behavior depends on offload mode, target ID parsing, RDC, and whether the effective triple is AMDGCN or SPIR-V; missing ROCm device libraries are fatal; several code paths are explicit workarounds for current AMDGPU ISA-linking and ThinLTO limitations.
