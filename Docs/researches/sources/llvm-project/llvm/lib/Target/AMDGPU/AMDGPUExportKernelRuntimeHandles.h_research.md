# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportKernelRuntimeHandles.h

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUExportKernelRuntimeHandles.h`
Purpose: Declares the new-pass-manager pass that externalizes AMDGPU kernel runtime handles.  
Key symbols/config: `AMDGPUExportKernelRuntimeHandlesPass::run`.  
Dependencies/integration: simple module pass interface.  
Risks/study notes: no policy here; all real matching logic is in the implementation.
