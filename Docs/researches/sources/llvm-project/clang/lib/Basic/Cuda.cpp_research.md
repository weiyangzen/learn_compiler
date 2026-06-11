# Research: sources/llvm-project/clang/lib/Basic/Cuda.cpp

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Basic/Cuda.cpp`
CUDA-version and GPU-architecture mapping utilities for Clang’s CUDA/offload support.

Important symbols:
- `CudaNameVersionMap` maps string versions, enum values, and `VersionTuple`s.
- Conversion helpers: `CudaVersionToString`, `CudaStringToVersion`, `ToCudaVersion`.
- Architecture/version policy: `MinVersionForOffloadArch`, `MaxVersionForOffloadArch`, `CudaArchToID`.
- Feature gating: `CudaFeatureEnabled(...)`.
- Classification helpers: `IsNVIDIAAcceleratedOffloadArch`, `IsNVIDIAFamilySpecificOffloadArch`.

Dependencies/integration:
- Works with `OffloadArch`, LLVM `VersionTuple`, and target-selection logic.

Risks/study notes:
- Hardcoded architecture/version tables require ongoing maintenance as CUDA and GPU generations evolve.
- AMD offload arches are intentionally treated as outside CUDA-version constraints.
