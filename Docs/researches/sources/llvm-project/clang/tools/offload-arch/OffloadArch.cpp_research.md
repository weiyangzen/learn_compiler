# Research: sources/llvm-project/clang/tools/offload-arch/OffloadArch.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/offload-arch/OffloadArch.cpp`
- Purpose: top-level CLI for enumerating offloading device architectures across AMD, NVIDIA, and Intel backends.
- Important symbols/config: options `-h`, `--only`, and `--verbose`; vendor dispatch table maps to AMD/KFD-or-HIP, CUDA, and Level Zero backends; legacy executable names `amdgpu-arch` and `nvptx-arch` override `--only`.
- Dependencies/integration/risk: central integrator for the offload-arch tool. Risk is intentionally simple aggregation semantics: it returns bitwise-AND of backend statuses, so mixed-vendor failures can collapse into a generic nonzero result with limited source attribution unless `--verbose` is used.
