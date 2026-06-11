# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCtorDtorLowering.h

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCtorDtorLowering.h`
Purpose: Declares the new-pass-manager wrapper for ctor/dtor lowering.  
Key symbols/config: `AMDGPUCtorDtorLoweringPass::run`.  
Dependencies/integration: only depends on `PassManager.h` and `Module`; implementation lives entirely in the `.cpp`.  
Risks/study notes: minimal surface area; the real behavior is in module transformation logic, not here.
