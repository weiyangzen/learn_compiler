# Research: sources/llvm-project/llvm/lib/CodeGen/MachineBranchProbabilityInfo.cpp

Source group: `group-006289-608d39e80ddc`
Grouped report: `Docs/researches/groups/group-006289-608d39e80ddc_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineBranchProbabilityInfo.cpp`
- Purpose: thin machine analysis exposing edge probabilities already stored on `MachineBasicBlock` successors.
- Important symbols/config: hidden thresholds `StaticLikelyProb` and `ProfileLikelyProb`; `MachineBranchProbabilityAnalysis`, `MachineBranchProbabilityInfoWrapperPass`, `MachineBranchProbabilityPrinterPass`; `isEdgeHot()` uses `StaticLikelyProb`.
- Dependencies: relies on `MachineBasicBlock::getSuccProbability`; analysis itself computes nothing from CFG/profile data in this file.
- Integration role: foundational query layer used by placement and other codegen passes for hot-edge tests and exact edge probabilities; printer pass dumps per-edge probabilities for diagnostics.
- Risks: `getEdgeProbability(Src, Dst)` does a linear successor search; correctness depends entirely on successor probabilities being populated elsewhere.
- Study notes: invalidation is explicitly stateless (`preservedWhenStateless`), so this analysis is cheap and effectively a view over current `MachineBasicBlock` metadata.
