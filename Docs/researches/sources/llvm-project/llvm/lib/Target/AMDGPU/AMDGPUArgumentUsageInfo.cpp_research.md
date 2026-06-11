# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUArgumentUsageInfo.cpp

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUArgumentUsageInfo.cpp`
Purpose: implements printing and fixed-layout queries for AMDGPU function argument/preload descriptors. Important symbols: `ArgDescriptor::print`, `AMDGPUFunctionArgInfo::getPreloadedValue`, `FixedABIFunctionInfo`, and `fixedABILayout`; dependencies include generated register classes, `LLT`, and hardcoded ABI registers like `SGPR0_SGPR1_SGPR2_SGPR3` and packed `VGPR31`. Integration/risk/study notes: this is explicit ABI mapping code, and the fixed layout shows exactly which preloaded values are actually assigned registers versus returned as null descriptors for unsupported/unassigned cases.
