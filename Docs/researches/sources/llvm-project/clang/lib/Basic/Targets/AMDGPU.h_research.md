# Research: sources/llvm-project/clang/lib/Basic/Targets/AMDGPU.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/AMDGPU.h`
- Purpose: Declares the final `AMDGPUTargetInfo` class and most of the target-specific semantic hooks for OpenCL/CUDA/HIP/HLSL-like compilation.
- Important symbols/config: stores `GPUKind`, raw `GPUFeatures`, `WavefrontSize`, `CUMode`, `HasImage`, `OffloadArchFeatures`, and canonical `TargetID`; inline helpers define pointer-width behavior by address space, flat-AS superset logic, OpenCL option enablement, null-pointer values, grid values, DWARF AS mapping, and target-ID synthesis.
- Dependencies/integration: ties together Clang `TargetInfo` with LLVM AMDGPU address-space constants and OpenMP grid metadata; many methods are device-language specific (`getOpenCLTypeAddrSpace`, `getCUDABuiltinAddressSpace`, `hasHIPImageSupport`).
- Risks: many semantic decisions are encoded inline in the header, so changes to AMDGPU AS numbering or feature conventions can silently desynchronize front-end and backend; `validateAsmConstraint()` accepts complex register spellings and special registers, which are ABI-sensitive.
- Study notes: this header is unusually policy-heavy; study it before the `.cpp` because many key behaviors are inline and not redefined elsewhere.
