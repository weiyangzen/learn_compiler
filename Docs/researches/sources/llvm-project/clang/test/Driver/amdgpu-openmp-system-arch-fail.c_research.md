# Research: sources/llvm-project/clang/test/Driver/amdgpu-openmp-system-arch-fail.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/amdgpu-openmp-system-arch-fail.c`
Purpose: negative OpenMP offload-arch autodetection tests using fake `amdgpu_arch` tools that fail or return empty output. Integration role: narrower companion to the HIP system-arch test, but for `-fopenmp-targets=amdgcn-amd-amdhsa`. Risk is environment/tool-script dependence.
