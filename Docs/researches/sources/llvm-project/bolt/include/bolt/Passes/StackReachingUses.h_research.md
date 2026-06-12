# Research: sources/llvm-project/bolt/include/bolt/Passes/StackReachingUses.h

## Purpose
Declares a backward dataflow analysis that propagates stack uses to earlier stores. It helps determine whether a stack store is later loaded or otherwise consumed.

## Important APIs/Data Structures
`StackReachingUses` derives from `InstrsDataflowAnalysis` with backward direction and stores a `FrameAnalysis` reference. Public APIs `isLoadedInDifferentReg()` and `isStoreUsed()` interpret reaching expression candidates for a given `FrameIndexEntry`.

## Control Flow
`preflight()` indexes stack-use expressions. Starting states are empty, confluence is union, transfer kills expressions overwritten by stack writes and gens stack loads/callee accesses. Queries inspect reaching uses at a store point.

## Dependencies
Depends on `DataflowAnalysis.h`, `FrameAnalysis`, `FrameIndexEntry`, and instruction frame-access annotations.

## Integration Points
Used by `FrameOptimizerPass::removeUnusedStores()` and `CalleeSavedAnalysis` to identify dead stores and callee-saved restore relationships.

## Risks
If frame analysis cannot distinguish stack slots, store-use answers must be conservative. The `IncludeLocalAccesses` flag changes semantics and callers must select it correctly for callee-only checks.

## Test/Build Signals
Signals include unused-store deletion only when no reaching use exists, correct identification of callee-saved loads into different registers, and annotation name `StackReachingUses`.
