# Research: sources/llvm-project/llvm/lib/CodeGen/WindowScheduler.cpp

Source group: `group-006317-9a99b4ec9f5b`
Grouped report: `Docs/researches/groups/group-006317-9a99b4ec9f5b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/WindowScheduler.cpp`
- Purpose: implements a pre-RA “window scheduling” software pipelining algorithm by triplicating a loop header MBB, trying multiple folded scheduling offsets, estimating II, and expanding the best result through `ModuloScheduleExpander`.
- Important symbols/config: statistics counters plus hidden knobs `window-search-num`, `window-search-ratio`, `window-ii-coeff`, `window-region-limit`, `window-diff-limit`, `window-ii-limit`; main flow is `run() -> initialize() -> preProcess() -> search/analyseII()/schedulePhi()/updateScheduleResult() -> expand()`.
- Dependencies/integration: relies on `MachineLoop`, `MachineSchedContext`, `LiveIntervals`, `ScheduleDAGInstrs`, `ResourceManager`, target hooks like `enableWindowScheduler()`, `analyzeLoopForPipelining()`, `isSchedulingBoundary()`, and `shouldIgnoreForPipelining()`.
- Risks/study notes: strict preconditions reject physical-reg defs, loop-carried phis, boundary/special MIs, or missing LIS. Triple-MBB register remapping and anti-register handling around phis are subtle; `serializeInputs`-style bugs do not apply here, but schedule validity hinges on `TriToOri`/`OriToCycle` consistency and live interval repair after every structural restore.
