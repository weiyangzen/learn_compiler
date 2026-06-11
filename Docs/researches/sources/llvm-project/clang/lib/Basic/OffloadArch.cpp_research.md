# Research: sources/llvm-project/clang/lib/Basic/OffloadArch.cpp

Source group: `group-004851-6bf570b9bea2`
Grouped report: `Docs/researches/groups/group-004851-6bf570b9bea2_research.md`

## `sources/llvm-project/clang/lib/Basic/OffloadArch.cpp`
- Purpose: maps `OffloadArch` enums to user-facing arch names, virtual arch names, and target triples for NVIDIA/AMD offload targets.
- Dependencies/integration: driver/offloading code can parse strings like `sm_90` or `gfx942` and choose the correct device triple; the large static table is the authoritative mapping visible here. Risks/study notes: lookup is linear over the static array, unknown values degrade to `"unknown"` / empty triples, and virtual-arch naming is intentionally different from physical arch naming for CUDA/AMDGPU workflows.
