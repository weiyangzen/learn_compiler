# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAliasAnalysis.cpp

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAliasAnalysis.cpp`
Purpose: implements AMDGPU address-space-based alias analysis for legacy and new PM pipelines. Important symbols: `AMDGPUAAResult::alias`, `getModRefInfoMask`, `AMDGPUAAWrapperPass`, and `AMDGPUExternalAAWrapper`; dependencies are `AMDGPU::addrspacesMayAlias`, `getUnderlyingObject`, and AMDGPU calling-convention/address-space rules. Integration/risk/study notes: the analysis gives fast `NoAlias` / `NoModRef` answers for incompatible or constant address spaces, plus a special-case for flat-vs-local/private pointers loaded from constant memory or kernel args, but otherwise falls back conservatively to `MayAlias`.
