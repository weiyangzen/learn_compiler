# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUArgumentUsageInfo.h

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUArgumentUsageInfo.h`
Purpose: declares the compact data model used to describe where AMDGPU ABI/preloaded arguments live. Important symbols: `ArgDescriptor` with `std::variant` storage plus mask support, `KernArgPreloadDescriptor`, `AMDGPUFunctionArgInfo::PreloadedValue`, the per-argument fields, and `PreloadKernArgs`; dependencies are MC register types and codegen `Register`. Integration/risk/study notes: the `Mask` field is critical for packed arguments like workitem IDs, and callers must respect `isSet()` / `isRegister()` rather than assuming every preloaded value maps to a physical register.
