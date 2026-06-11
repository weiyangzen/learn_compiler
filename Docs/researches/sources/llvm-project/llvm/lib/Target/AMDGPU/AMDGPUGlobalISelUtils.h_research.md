# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelUtils.h

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelUtils.h`
Purpose: Declares small reusable AMDGPU GlobalISel utilities.  
Key symbols/config: `getBaseWithConstantOffset`, `IntrinsicLaneMaskAnalyzer`, `buildReadAnyLane`, and `buildReadFirstLane`.  
Dependencies/integration: interface used by multiple AMDGPU GlobalISel passes/helpers; forward declares MIR and register-bank types to keep compile coupling low.  
Risks/study notes: header comments capture an important limitation: lane-mask analysis intentionally finds only selected `s32/s64` mask forms because TableGen/uniformity rules already force many others into SGPR-friendly paths.
