# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/MaterializationUtils.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/MaterializationUtils.h`
Purpose: declares utilities for identifying and performing rematerialization during coroutine frame construction. Important symbols: `isTriviallyMaterializable`, `doRematerializations`. Dependencies: `SuspendCrossingInfo` and a callback-based materializability policy. Integration role: helper layer used from `BaseABI::buildCoroutineFrame` to avoid spilling recomputable values into coroutine frames. Risks/study notes: header documents that rematerialization policy is partly caller-supplied, so optimization quality depends on that callback.
