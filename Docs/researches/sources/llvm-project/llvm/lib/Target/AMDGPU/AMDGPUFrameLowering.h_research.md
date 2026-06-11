# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFrameLowering.h

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFrameLowering.h`
Purpose: Declares the AMDGPU frame-lowering class and stack-width API.  
Key symbols/config: constructor forwarding target frame parameters and `getStackWidth(const MachineFunction&)`.  
Dependencies/integration: shared base for AMDGPU frame-layout policy.  
Risks/study notes: the only AMDGPU-specific API exposed here is stack-width reporting, which matches the limited implementation in the `.cpp`.
