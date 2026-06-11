# Research: sources/llvm-project/clang/tools/offload-arch/AMDGPUArchByHIP.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/offload-arch/AMDGPUArchByHIP.cpp`
- Purpose: implements AMD GPU architecture detection through dynamically loaded HIP runtime APIs for the `offload-arch` tool.
- Important symbols/config: defines version-specific `hipDeviceProp_tR0600` and `R0000` layout shims to read `gcnArchName`; CLI option `--hip-api-version` can force `auto`, `r0600`, `r0000`, or `unversioned`; Windows-only search logic prefers highest-version `amdhip64_*.dll` and primes dependency resolution with `LoadLibraryExW`.
- Dependencies/integration/risk: depends on LLVM support libraries, dynamic loading, and platform APIs; invoked from `OffloadArch.cpp`. Largest risk is binary-layout coupling to HIP runtime struct layouts and symbol names across versions, especially since the code intentionally reimplements ABI slices instead of including HIP headers.
