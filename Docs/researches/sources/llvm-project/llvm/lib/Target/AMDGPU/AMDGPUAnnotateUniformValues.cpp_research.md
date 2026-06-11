# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAnnotateUniformValues.cpp

Source group: `group-006429-e4d07297ba6c`
Grouped report: `Docs/researches/groups/group-006429-e4d07297ba6c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAnnotateUniformValues.cpp`
Purpose: function pass that adds AMDGPU-specific IR metadata describing uniform values and provably unclobbered global loads. Important symbols: visitor methods `visitCondBrInst` and `visitLoadInst`, metadata keys `amdgpu.uniform` and `amdgpu.noclobber`, and dependencies on `UniformityInfo`, `MemorySSA`, `AAResults`, plus `AMDGPU::isClobberedInFunction`. Integration/risk/study notes: it only annotates branch conditions, load pointers, and entry-function global loads, so it is intentionally narrow; consumers downstream must treat the metadata as opportunistic hints, not exhaustive facts.
