# Research: sources/llvm-project/clang/lib/Basic/Targets/SPIR.cpp

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/SPIR.cpp`
Implements builtin shard registration for common, OpenCL, and Vulkan SPIR-V builtins; emits SPIR/SPIR32/SPIR64 and SPIR-V macros; and provides the AMDGCN-flavored SPIR-V adapter that delegates register/constraint/builtin/CPU logic to a static `AMDGPUTargetInfo`. Important symbols are `BaseSPIRVTargetInfo::getTargetBuiltins`, the various `getTargetDefines` overrides, and `SPIRV64AMDGCNTargetInfo::setAuxTarget`, which mirrors AMDGPU aux-target copy behavior while preserving unsupported long-double/float128 formats. Risk/study note: the AMDGCN specialization is a hybrid target, so some semantics come from SPIR-V policy and others are reused directly from AMDGPU.
