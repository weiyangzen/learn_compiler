# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFrameLowering.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUFrameLowering.cpp`
Purpose: Basic implementation of `AMDGPUFrameLowering`, currently only constructor/destructor plumbing plus stack-width query.  
Key symbols/config: `AMDGPUFrameLowering::getStackWidth` always returns `1`.  
Dependencies/integration: derives from `TargetFrameLowering`; comments describe intended vector-stack layout semantics for wider stack widths.  
Risks/study notes: hardcoded width means backend behavior ignores the richer conceptual model documented in comments; this is a likely extension point for targets/frontends needing non-scalarized stack layouts.
