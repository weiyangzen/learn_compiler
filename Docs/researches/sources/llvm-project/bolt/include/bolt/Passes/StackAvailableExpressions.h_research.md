# Research: sources/llvm-project/bolt/include/bolt/Passes/StackAvailableExpressions.h

## Purpose
Declares a forward stack available expressions analysis used to find redundant stack reloads. It tracks equivalences between stack frame locations and register or immediate values.

## Important APIs/Data Structures
`StackAvailableExpressions` derives from `InstrsDataflowAnalysis` with `BitVector` state and stores `RegAnalysis` and `FrameAnalysis` references. It declares expression setup, start states, intersection confluence, kill checks, and transfer logic.

## Control Flow
The analysis populates stack store expressions, starts with appropriate available sets, intersects predecessor states, kills expressions when an instruction clobbers the source register or stack slot, and gens new stack definitions from frame-accessing stores.

## Dependencies
Depends on `DataflowAnalysis.h`, `RegAnalysis`, `FrameAnalysis`, frame-index annotations, and register clobber/alias information.

## Integration Points
Consumed by `FrameOptimizerPass::removeUnnecessaryLoads()` to replace redundant stack loads with register moves, immediate loads, or deletable self-moves.

## Risks
The analysis is only as sound as frame alias and register clobber data. Missing a kill can replace a real load with a stale value; excessive kills reduce optimization.

## Test/Build Signals
Signals include redundant load conversions/deletions in frame optimizer stats, correct behavior around calls and stores to the same frame offset, and annotation name `StackAvailableExpressions`.
