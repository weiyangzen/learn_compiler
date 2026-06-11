# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineUniformityAnalysis.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineUniformityAnalysis.h`
- Purpose: Machine IR instantiation of LLVM’s generic uniformity analysis.
- Important symbols: `MachineUniformityInfo` alias for `GenericUniformityInfo<MachineSSAContext>`, `computeMachineUniformityInfo`, legacy `MachineUniformityAnalysisPass`, new-PM `MachineUniformityAnalysis`, and `MachineUniformityPrinterPass`.
- Dependencies: generic uniformity framework, machine cycle analysis, machine dominators, machine SSA context.
- Integration role: provides divergence/uniformity facts to targets or transforms operating after IR lowering.
- Risks: `HasBranchDivergence` can collapse analysis to a dummy “all uniform” result; consumers need to know whether the target meaningfully supports divergence.
- Study notes: this file is mostly adapter/pipeline glue; the interesting logic likely lives in the generic analysis plus the compute helper.
