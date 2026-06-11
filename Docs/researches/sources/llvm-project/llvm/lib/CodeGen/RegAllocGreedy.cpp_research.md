# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocGreedy.cpp

Source group: `group-006299-59fe8ef2eeda`
Grouped report: `Docs/researches/groups/group-006299-59fe8ef2eeda_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocGreedy.cpp`
- Purpose: production-oriented greedy register allocator with prioritized queueing, eviction advisors, splitting, spilling, last-chance recoloring, hint repair, and remark/stat reporting.
- Important symbols:
  - Pass shell: `RAGreedyLegacy`, `RAGreedyPass`, `RequiredAnalyses`, `run`.
  - Queue policy: `enqueue`, `dequeue`, `DefaultPriorityAdvisor::getPriority`.
  - Allocation core: `tryAssign`, `tryEvict`, `selectOrSplitImpl`, `selectOrSplit`.
  - Splitting: `trySplit`, `tryRegionSplit`, `tryBlockSplit`, `tryInstructionSplit`, `tryLocalSplit`, `splitAroundRegion`.
  - Recoloring: `tryLastChanceRecoloring`, `mayRecolorAllInterferences`, `tryRecoloringCandidates`, `tryHintRecoloring`, `tryHintsRecoloring`.
  - Cost/stats: `initializeCSRCost`, `calcSpillCost`, `computeStats`, `reportStats`.
- Configuration/behavior:
  - Many CLI knobs tune spill mode, recoloring depth/interference limits, CSR first-use costs, region-growth budget, priority ordering, local assignment direction, and hint-splitting threshold.
  - Uses `LiveRangeStage` state machine (`RS_New`..`RS_Done`) to control retry/split/spill progression and avoid infinite splitting.
  - Supports both legacy and new PM, plus pluggable eviction and priority advisors.
  - CSR-first-use cost can cause pre-splitting or spilling instead of using a callee-saved register the first time.
- Dependencies:
  - Broad integration with `LiveIntervals`, `LiveRegMatrix`, `SlotIndexes`, `VirtRegMap`, `SplitAnalysis`, `SplitEditor`, `InterferenceCache`, `SpillPlacement`, loop/dominator/block-frequency analyses, optimization remarks, advisors, spiller, debug-variable tracking.
- Integration role:
  - Main optimized-build allocator for LLVM backends; orchestrates most advanced RA heuristics visible in this subset.
  - Connects allocation decisions to downstream diagnostics and optimization remarks about spills/reloads/copies.
- Risks:
  - High algorithmic complexity; many heuristics interact through cascade numbers, stage transitions, advisor decisions, and split/recolor cutoffs.
  - Recoloring/search cutoffs can turn hard failures into diagnostics about depth/interference exhaustion.
  - Splitting correctness relies on consistent `SplitAnalysis`/`SplitEditor`/`LiveDebugVariables` synchronization.
- Study notes:
  - Read in layers: `run` setup, `DefaultPriorityAdvisor`, `selectOrSplitImpl`, then splitting and recoloring helpers.
  - The allocator’s structure is “assign if possible, evict if cheap, defer once, split, spill, recolor as last resort.”
