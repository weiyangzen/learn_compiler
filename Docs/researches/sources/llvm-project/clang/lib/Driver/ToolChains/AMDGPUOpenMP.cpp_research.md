# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPUOpenMP.cpp

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPUOpenMP.cpp`
- Purpose: OpenMP-offload specialization of ROCMToolChain that reuses host toolchain behavior where possible while injecting AMDGPU device specifics.
- Important symbols/config:
  - Constructor stores `HostTC` and adds the driver directory to program paths for `amdgpu-arch` discovery.
  - `addClangTargetOptions` first delegates to `HostTC`, then appends AMDGPU device bitcode libs for OpenMP offload when `-offloadlib` is enabled.
  - `TranslateArgs` starts from `HostTC.TranslateArgs`, filters unsupported sanitizer coverage, suppresses `-fsanitize=` if GPU sanitization is disabled, forwards remaining args, and forces `-mcpu=<BoundArch>` when present.
  - Warning/include/stdlib/MSVC-version behavior is mostly delegated back to the host toolchain.
  - `getDeviceLibs` returns only common ROCm device libraries when a valid target ID exists.
- Dependencies: `ROCMToolChain`, host `ToolChain`, Clang offload action kinds, option filtering.
- Integration role: adapter layer between host OpenMP compilation semantics and AMDGPU device code generation. It preserves host-side policy for many language/system concerns while attaching ROCm device libraries.
- Risks:
  - Double-delegation can be subtle: host target options are added before AMDGPU device additions, so ordering changes can affect CC1 behavior.
  - Missing or invalid `BoundArch`/target ID means no device libs.
  - Unsupported options are only diagnosed here for selected cases; other host options may still flow through and rely on deeper validation.
- Study notes: compare this file against `ROCMToolChain` to see what OpenMP intentionally inherits from the host versus what is device-only.
