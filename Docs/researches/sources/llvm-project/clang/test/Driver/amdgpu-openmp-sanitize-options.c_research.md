# Research: sources/llvm-project/clang/test/Driver/amdgpu-openmp-sanitize-options.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/amdgpu-openmp-sanitize-options.c`
Purpose: extensive OpenMP-offload sanitizer matrix for AMDGPU, checking host/device ASan enablement, xnack requirements, unsupported sanitizers, ROCm path failure modes, sanitizer-coverage rejection/warnings, and `-Xarch_device` hard errors. Important symbols are the large prefix set (`HOSTSAN`, `GPUSAN`, `SAN`, `NOXNACK`, `INVALIDCOMBINATION*`, `WARNSANCOV`, etc.) and `%S/Inputs/rocm`. Integration role: critical coverage for how the driver splits sanitizer intent between host and AMDGPU device pipelines. Risks are very high brittleness to tool invocation formatting, offload-binary metadata text, and sanitizer policy changes.
