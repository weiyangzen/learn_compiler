# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUResourceUsageAnalysis.h

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUResourceUsageAnalysis.h`
- Purpose: declares the shared resource-usage result type plus both legacy and new-PM analysis wrappers.
- Core data model: `AMDGPUResourceUsageAnalysisImpl::SIFunctionResourceInfo` stores register counts, stack sizes, barrier count, callgraph/resource flags, and `SmallVector<const Function *> Callees`.
- Important symbols: `AMDGPUResourceUsageAnalysisImpl::analyzeResourceUsage`, `AMDGPUResourceUsageAnalysisWrapperPass`, and `AMDGPUResourceUsageAnalysis` with `AnalysisInfoMixin`.
- Dependencies: machine-pass infrastructure (`MachineFunctionPass`), pass manager (`PassManager.h`), and forward declarations for `MachineFunction`, `GCNTargetMachine`, `GCNSubtarget`.
- Integration role: provides a single result structure reused by both pass managers, which keeps downstream consumers independent of legacy/new-PM choice.
- Risks: result fields are raw counters/flags with no encapsulation, so downstream code must interpret combinations carefully; `Callees` only records direct known functions, not full closure.
- Study notes: read this first to understand the output contract, then map each field to the implementation logic in the `.cpp`.
