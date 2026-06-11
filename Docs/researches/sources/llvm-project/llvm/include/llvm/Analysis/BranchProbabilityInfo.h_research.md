# Research: sources/llvm-project/llvm/include/llvm/Analysis/BranchProbabilityInfo.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/BranchProbabilityInfo.h`
- Purpose: function analysis for edge probabilities in CFGs, normalized per predecessor block so outgoing probabilities sum to 1.
- Important symbols/config: `getEdgeProbability()` by successor index or destination block, `isEdgeHot()`, mutation helpers `setEdgeProbability`, `copyEdgeProbabilities`, `swapSuccEdgesProbabilities`, and `getBranchProbStackProtector()`. Storage is compact: flat `Probs` plus per-block `EdgeStarts`.
- Dependencies/integration: built from `Function`, `LoopInfo`, optionally `TargetLibraryInfo`, `DominatorTree`, `PostDominatorTree`; consumed directly by BFI, CFG printers, and transforms updating CFG edge weights.
- Risks: probabilities are attached to successor positions, so CFG rewrites that reorder successors must update BPI carefully; the header documents heuristic fallbacks when profile data is absent or overridden by unreachable-edge logic.
- Study notes: the three-stage comment is the key design summary: profile translation, propagated block weights, then local heuristics.
