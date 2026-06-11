# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCodeGenPrepare.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCodeGenPrepare.cpp`
Purpose: Large IR-level AMDGPU preparation pass that rewrites math, division, PHIs, addrspace casts, loads, and selected intrinsics before instruction selection.  
Key symbols/config: hidden CLI toggles like `WidenLoads`, `BreakLargePHIs`, `UseMul24Intrin`, `ExpandDiv64InIR`, `DisableIDivExpand`, `DisableFDivExpand`; central visitor `AMDGPUCodeGenPrepareImpl`; targeted transforms include mul24 formation, integer division expansion/shrinking, fdiv/rsq/rcp/fdiv.fast/sqrt/log/fract rewrites, large-PHI breakup, nonnull addrspacecast lowering, mbcnt-to-workitem-id, and dot4 combines.  
Dependencies/integration: depends on `GCNSubtarget`, `AMDGPUTargetMachine`, `UniformityInfo`, TLI/TTI/AssumptionCache/DominatorTree/ValueTracking, AMDGPU intrinsics, and both legacy/new pass managers; many rewrites are explicitly shaped for SelectionDAG shortcomings or AMDGPU ISA properties.  
Risks/study notes: this file is ABI/codegen sensitive because it changes IR semantics via accuracy/denormal assumptions, fast-math interpretation, and CFG-affecting 64-bit division expansion; `DeadVals` deferred cleanup and `FlowChanged` preservation logic are central to correctness; comments often explain why a transform is backend-specific or intentionally deferred to later stages.
