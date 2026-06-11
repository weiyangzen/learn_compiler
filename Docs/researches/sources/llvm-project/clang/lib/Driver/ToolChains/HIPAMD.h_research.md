# Research: sources/llvm-project/clang/lib/Driver/ToolChains/HIPAMD.h

Source group: `group-004904-47228f610c3b`
Grouped report: `Docs/researches/groups/group-004904-47228f610c3b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/HIPAMD.h`
- Purpose: declares the AMDGCN linker tool plus the `HIPAMDToolChain` and `SPIRVAMDToolChain` interfaces.
- Important symbols/configuration: `tools::AMDGCN::Linker` exposes separate helpers for LLD, LLVM-link, and SPIR-V emission. `HIPAMDToolChain` overrides translation, target options, warnings, include propagation, HIP include handling, device library discovery, MSVC version forwarding, and target ID checking; it also defaults DWARF to v5. `SPIRVAMDToolChain` is a thinner ROCm-based toolchain with only a custom linker.
- Dependencies/integration: `HIPAMDToolChain` stores a host toolchain reference and exposes it as `getAuxTriple()`, making host/device coordination explicit.
- Risks/study notes: header makes clear that HIP AMD toolchains are mostly wrappers around ROCm plus host-toolchain delegation, with only the linker and device-library policy being strongly platform-specific here.
