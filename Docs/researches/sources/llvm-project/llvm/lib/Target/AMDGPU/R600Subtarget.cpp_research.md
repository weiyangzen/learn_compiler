# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600Subtarget.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Subtarget.cpp`
Purpose: constructs and initializes the R600 subtarget object. Important symbols: `R600Subtarget` ctor, `initializeSubtargetDependencies`, generated `ParseSubtargetFeatures`, `LocalMemorySize = AddressableLocalMemorySize`, `InstrItins`, and derived booleans `HasMulU24` / `HasMulI24`. Integration/risk: this is the runtime bridge from TableGen features to backend behavior; only a few derived flags are set manually here, so most target capability comes from generated subtarget info.
