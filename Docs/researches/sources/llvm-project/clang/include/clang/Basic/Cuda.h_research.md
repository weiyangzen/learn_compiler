# Research: sources/llvm-project/clang/include/clang/Basic/Cuda.h

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Cuda.h`
Declares CUDA frontend utility types and queries. Important symbols are `CudaVersion`, `CUDAFunctionTarget`, `CudaFeature`, version conversion helpers, per-architecture min/max supported toolkit queries, and architecture classification helpers like `CudaArchToID`, `IsNVIDIAAcceleratedOffloadArch`, and `IsNVIDIAFamilySpecificOffloadArch`; `FULLY_SUPPORTED`, `PARTIALLY_SUPPORTED`, and `NEW` encode policy thresholds. It depends on `OffloadArch.h` plus LLVM `Twine`/`VersionTuple`, and sits at the boundary between driver/toolchain version logic and CUDA semantic/codegen checks. Risks are temporal: every new CUDA release or architecture needs explicit updates here to keep support warnings and gating correct.
