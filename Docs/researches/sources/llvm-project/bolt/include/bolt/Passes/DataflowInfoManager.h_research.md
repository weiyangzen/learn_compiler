# Research: sources/llvm-project/bolt/include/bolt/Passes/DataflowInfoManager.h

## Purpose
Provides a per-function cache and invalidation hub for expensive dataflow analyses. It lets transform passes reuse analysis results for a `BinaryFunction` while giving them explicit invalidation methods after they mutate instructions or CFG.

## Important APIs/Data Structures
`DataflowInfoManager` stores pointers to `RegAnalysis`, `FrameAnalysis`, the `BinaryContext`, the target `BinaryFunction`, and lazy `unique_ptr` instances for reaching defs/uses, liveness, stack reaching uses, dominator/post-dominator analysis, stack pointer tracking, reaching instructions, stack allocation analysis, and instruction-to-BB maps.

## Control Flow
Clients call getters such as `getReachingDefs()` or `getDominatorAnalysis()`; the implementation lazily constructs and runs the analysis if missing. After a transformation, clients call the corresponding `invalidate*` method or `invalidateAll()` so the next getter recomputes from current function state.

## Dependencies
The manager includes all managed analysis headers and depends on `RegAnalysis` and `FrameAnalysis` being supplied when analyses require register or frame semantics. Annotation allocation is coordinated through the stored allocator id.

## Integration Points
Used by optimization passes that need multiple related dataflow products, such as frame optimization, shrink wrapping, jump-table footprint reduction, MCF equalization, and Stoke metadata extraction. `getParentBB()` bridges `ProgramPoint` values to instruction ownership using the cached instruction map.

## Risks
Incorrect or missed invalidation is the main risk: data structures reference `MCInst` and `BinaryBasicBlock` pointers that become stale after CFG edits, instruction insertion, deletion, or block splitting. The manager does not infer invalidation automatically.

## Test/Build Signals
Useful signals include no use-after-free/assertions after transformations, stable recomputation after `invalidateAll()`, and downstream pass results changing appropriately when a function is edited between getter calls.
