# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPU.cpp

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPU.cpp`
- Purpose: AMDGPU/ROCm toolchain implementation covering ROCm installation discovery, device bitcode library selection, HIP runtime detection, AMDGPU linking, target feature translation, sanitizer support, and OpenCL/HIP/OpenMP device configuration.
- Important symbols/config:
  - `RocmInstallationDetector` is the major subsystem. It discovers ROCm/HIP roots, parses HIP version files, scans device-library directories, tracks common bitcode libs (`ocml`, `ockl`, `opencl`, ABI/version libs, wavefront/unsafe-math/finite-only libs, ASan runtime), and exposes validation helpers.
  - `CommonBitcodeLibsPreferences` derives library choices from code object version, GPU arch attributes, offload kind, math flags, wavefront size, denormal handling, and GPU sanitizer enablement.
  - `amdgpu::Linker::ConstructJob` builds the AMDGPU link step, adds LTO options, target features via `-plugin-opt=-mattr=...`, runtime/sanitizer libs, and optional `crt1.o`.
  - `AMDGPUToolChain::TranslateArgs` rewrites legacy `-march` to `-mcpu`, resolves `-mcpu=native` using `amdgpu-arch`, validates target IDs, and injects OpenCL defaults.
  - `ROCMToolChain::addClangTargetOptions` adds ROCm/OpenCL/common bitcode libraries to CC1, guarded by `-offloadlib`, SPIR-V, LLVM environment, and validated ROCm installation state.
  - Sanitizer gating is target-ID aware: ASan support depends on `xnack+` availability (`isXnackAvailable`).
- Dependencies: Clang target-ID parsing, common driver helpers, LLVM AMDGPU target parser/host detection, VFS/process execution, device code object version utilities, and sanitizer handling.
- Integration role: this is both a concrete target toolchain and a runtime-discovery layer for GPU offloading. It bridges front-end flags into backend features and links ROCm-provided bitcode into device compilation.
- Risks:
  - Discovery logic has many search-path fallbacks (`--rocm-path`, env vars, relative-to-clang, `/opt/rocm*`, `/usr/local`, `/usr`); diagnosing which candidate won is important.
  - Library selection depends on exact file naming conventions and GPU arch canonicalization; missing one file can disable offloading.
  - `-mcpu=native` shells out to `amdgpu-arch`; tool availability and multi-GPU disagreements are explicit failure/warning cases.
  - HIP standard parallelism include setup has multiple independently overrideable paths and late diagnostics.
- Study notes: separate the file mentally into three parts: ROCm/HIP discovery, generic AMDGPU toolchain policy, and ROCM-specific device library injection. The discovery code dominates the complexity.
