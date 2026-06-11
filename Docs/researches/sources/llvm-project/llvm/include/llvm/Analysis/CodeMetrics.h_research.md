# Research: sources/llvm-project/llvm/include/llvm/Analysis/CodeMetrics.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CodeMetrics.h`
- Purpose: compact cost/shape summary of code regions, mainly for inlining and duplication heuristics.
- Important symbols: `CodeMetrics` fields such as `exposesReturnsTwice`, `isRecursive`, `notDuplicatable`, `usesDynamicAlloca`, `Convergence`, `NumInsts`, `NumBBInsts`, `NumCalls`, `NumInlineCandidates`, `NumVectorInsts`, `NumRets`; analyzers `analyzeBasicBlock` and `collectEphemeralValues`.
- Dependencies/integration: relies on `TargetTransformInfo`, `AssumptionCache`, loops/functions, ephemeral-value filtering. Consumed by inliner-like profitability decisions.
- Risks: metrics are heuristic summaries, not semantic proofs; quality depends on `TTI` and on excluding ephemeral assumptions correctly.
- Study notes: treat this as a feature vector for heuristics rather than an analysis with strong invariants.
