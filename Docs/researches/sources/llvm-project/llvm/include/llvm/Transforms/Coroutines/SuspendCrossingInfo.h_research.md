# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/SuspendCrossingInfo.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/SuspendCrossingInfo.h`
Purpose: CFG analysis that answers whether paths between blocks or defs/uses cross coroutine suspend points. Important symbols: `BlockToIndexMapping`, `SuspendCrossingInfo`, internal `BlockData`, query APIs `hasPathCrossingSuspendPoint`, `hasPathOrLoopCrossingSuspendPoint`, and overloads of `isDefinitionAcrossSuspend`. Dependencies: bitvectors, postorder traversal, basic-block/function IR, coroutine intrinsic wrappers. Integration role: foundational analysis for deciding spills/rematerialization in coroutine lowering. Risks/study notes: comment explicitly says CFG mutations invalidate the analysis; special cases for retcon/async suspend uses and suspend-defined values matter for correctness.
