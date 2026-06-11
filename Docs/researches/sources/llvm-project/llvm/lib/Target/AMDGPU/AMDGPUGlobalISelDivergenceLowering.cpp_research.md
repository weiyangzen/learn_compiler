# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelDivergenceLowering.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelDivergenceLowering.cpp`
Purpose: MachineFunction pass that lowers divergent and temporally divergent GlobalISel values, especially `i1` phis, into lane-mask form.  
Key symbols/config: pass `AMDGPUGlobalISelDivergenceLowering`, helper subclass `DivergenceLoweringHelper`, methods for candidate collection, lane-mask constraining, merge construction, `lowerTemporalDivergence`, `lowerTemporalDivergenceI1`, and final `lowerPhis()` call inherited from `PhiLoweringHelper`.  
Dependencies/integration: relies on `MachineUniformityAnalysis`, dominator/postdominator trees, `SILowerI1Copies` lane-mask lowering support, `AMDGPUGlobalISelUtils`, and AMDGPU-specific lane-mask opcodes from `LaneMaskConstants`.  
Risks/study notes: ordering is deliberate: temporal divergence lowering runs before generic phi lowering because phi lowering can delete or over-merge needed structures; comments note current dependence on LCSSA-like single-incoming phis for some uniform uses outside cycles.
