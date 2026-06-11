# Research: sources/llvm-project/llvm/lib/Analysis/BranchProbabilityInfo.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/BranchProbabilityInfo.cpp`
- Purpose: computes branch edge probabilities using metadata first, then structural/semantic heuristics when profile data is absent.
- Important symbols/config:
  - Legacy pass registration: `BranchProbabilityInfoWrapperPass`; new PM entry: `BranchProbabilityAnalysis`.
  - Heuristic constants/tables: loop branch weights (`LBH_*`), unreachable probability (`UR_TAKEN_PROB`), pointer/zero/libcall/FP compare tables.
  - `BlockExecWeight`: absolute execution weight lattice for unreachable/noreturn/unwind/cold/default blocks.
  - `BPIConstruction`: internal builder coordinating SCC info, estimated block/loop weights, and heuristic application.
  - `SccInfo`: detects irreducible SCCs and classifies SCC headers/exiting blocks.
  - `calcMetadataWeights`, `calcEstimatedHeuristics`, `calcPointerHeuristics`, `calcZeroHeuristics`, `calcFloatingPointHeuristics`: ordered rule stack.
- Dependencies: `LoopInfo`, `DominatorTree`, `PostDominatorTree`, `TargetLibraryInfo`, CFG iterators, constant folding helpers, branch weight metadata.
- Integration role: feeds `BlockFrequencyInfo`, CFG printers, hot-edge queries, and any optimization needing branch bias. Also supports both legacy and new pass managers.
- Risks:
  - Heuristic ordering matters; metadata fully overrides later heuristics except unreachable-path clamping.
  - SCC handling assumes irreducible SCCs are not nested.
  - Estimated loop weights are propagated via max-successor weight, which is intentionally approximate.
  - Scaling to 32-bit totals may perturb fine-grained ratios.
- Study notes: the most important control path is `calculate()`: estimate block/loop weights first, then walk blocks in post-order and apply heuristics in priority order until one succeeds.
