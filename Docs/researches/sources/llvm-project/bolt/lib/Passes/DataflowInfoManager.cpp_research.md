# Research: sources/llvm-project/bolt/lib/Passes/DataflowInfoManager.cpp

## Purpose
`DataflowInfoManager.cpp` implements lazy construction and invalidation for per-function data-flow analyses. It centralizes ownership of reaching definitions/uses, liveness, dominators, stack analyses, reaching instructions, stack pointer tracking, and instruction-to-block maps.

## Important APIs/Data Structures
- `DataflowInfoManager` stores optional analysis instances such as `RD`, `RU`, `LA`, `SRU`, `DA`, `PDA`, `SPT`, `RI`, `RIB`, `SAA`, and `InsnToBB`.
- Getter methods construct the analysis on first use, run it, and return a reference.
- Invalidation methods reset cached analysis objects.
- `invalidateAll()` clears all cached state.
- `AllocatorId` is passed to analyses that need thread-safe MC annotation allocation.

## Control Flow
Each getter first returns an existing cached analysis if present. Otherwise it checks required prerequisites, constructs the analysis with the current `BinaryFunction` and allocator id, runs it, stores it, and returns it. `getStackPointerTracking` also invalidates stack allocation analysis when the tracking result is invalidated because stack allocation depends on stack pointer state. `getInsnToBBMap` builds a map by scanning every instruction in every block.

## Dependencies
The manager depends on analysis classes from BOLT pass headers: `RegAnalysis`, `ReachingDefOrUse`, `LivenessAnalysis`, `StackReachingUses`, `DominatorAnalysis`, `StackPointerTracking`, `ReachingInsns`, and `StackAllocationAnalysis`. Some getters require `RegAnalysis` or `FrameAnalysis` pointers to be present.

## Integration Points
`FrameOptimizer` and shrink-wrapping use this manager to request analyses on demand without eagerly running every analysis for every function. It is also the natural place to invalidate cached facts after instruction or CFG mutation.

## Risks
- Getters assert if required analysis dependencies are absent.
- Cached analyses become stale after CFG or instruction mutations unless the caller invalidates them.
- The instruction-to-block map uses raw `MCInst *` keys, so it is invalidated by instruction erasure, movement, or replacement.

## Test/Build Signals
Tests should verify lazy execution, repeated getter reuse, dependency assertions in debug builds, invalidation behavior, stack-pointer/stack-allocation dependency invalidation, and map correctness after rebuilding. Build coverage is through `LLVMBOLTPasses`.
