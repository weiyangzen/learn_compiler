# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/SpillUtils.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/SpillUtils.h`
Purpose: declares utilities for collecting spill candidates, allocas, and placement information for coroutine frame lowering. Important symbols: `SpillInfo`, `AllocaInfo`, collection functions, `sinkSpillUsesAfterCoroBegin`, `getSpillInsertionPt`. Dependencies: dominator tree, `CoroShape`, `SuspendCrossingInfo`. Integration role: frame-layout preparation layer used by coroutine lowering to decide what crosses suspend points and must be spilled. Risks/study notes: async/retcon conventions assume spill uses can be sunk after `coro.begin`; alias tracking on allocas uses `optional<APInt>` offsets, hinting at partial alias precision.
