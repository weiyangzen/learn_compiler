# Research: sources/llvm-project/clang/include/clang/Basic/TargetOptions.h

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/TargetOptions.h`
- Purpose: holds user- and driver-provided target configuration used to construct and adjust `TargetInfo`.
- Important symbols/configuration: stores triple, host triple, CPU/tune CPU, FP math unit, ABI, EABI, linker version, raw and canonical feature vectors/maps, OpenCL feature settings, `ForceEnableInt128`, NVPTX short pointers, AMDGPU code object/printf mode, code model, SDK versions, Darwin target variant, DXIL validator version, and HLSL entry point.
- Dependencies/integration: depends on `OpenCLOptions.h`, LLVM version and target option enums; this object is mutable input to `TargetInfo::CreateTargetInfo` and related target initialization paths.
- Risks/study notes: the split between `FeaturesAsWritten`, canonical `Features`, and `FeatureMap` matters; downstream code can observe rewritten features, so tooling that wants exact CLI intent should use the “as written” fields.
