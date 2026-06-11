# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPU.h

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPU.h`
- Purpose: declarations for the AMDGPU linker tool, generic AMDGPUToolChain, and ROCMToolChain extensions.
- Important symbols/config:
  - `tools::amdgpu::Linker` models `ld.lld` as the default device linker.
  - `AMDGPUToolChain` exposes defaults such as DWARF v5, PIC on, no profiling, native LLVM support, and `ld.lld` as default linker.
  - Public/virtual surface includes `TranslateArgs`, target/include/warning hooks, denormal-mode helpers, `getSystemGPUArchs`, target-ID parsing/checking, and sanitizer support.
  - `ROCMToolChain` adds ROCm device-bitcode integration and a helper to diagnose unsupported options, with different severity for explicit device args.
- Dependencies: `Generic_ELF`, Clang target-ID types, LLVM AMDGPU parser types.
- Integration role: declares the split between generic AMDGPU behavior and ROCm-specific runtime/device-lib behavior, which is then further specialized by OpenMP in another file.
- Risks: several helpers are virtual/protected and intended for reuse by derived toolchains; subtle contract changes here can ripple into HIP/OpenMP/SPIR-V variants.
- Study notes: this header is the quickest map of reusable AMDGPU hooks: argument rewriting, feature derivation, denormal policy, and device-library plumbing.
