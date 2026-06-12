# Research: sources/llvm-project/bolt/lib/Passes/StackReachingUses.cpp

## Purpose
This file implements `StackReachingUses`, a data-flow analysis that tracks stack loads and argument-stack accesses reaching program points. It helps determine whether a stack store is used later, whether it is loaded into a different register, and whether external argument accesses may consume a stack slot.

## Important APIs and Data Structures
Key methods are `preflight`, `computeNext`, `doesXKillsY`, `isStoreUsed`, and `isLoadedInDifferentReg`. The expression universe contains simple stack loads from `FrameAnalysis` plus instructions with `ArgAccesses`. States are `BitVector`s over `Expressions`.

Important data structures include `FrameIndexEntry` for load/store metadata, `ArgAccesses` and `ArgInStackAccess` for stack argument use summaries, and expression iterators supplied by the data-flow base class.

## Control Flow
`preflight` records every stack load and every instruction whose argument-access summary is non-empty or assumes all stack arguments. `computeNext` kills reaching loads fully overwritten by a simple store at the current instruction, then generates the current load or argument-access instruction. `doesXKillsY` only kills when a simple store covers the full byte range of a simple load.

`isStoreUsed` checks a candidate range of reaching expressions for overlap with a store. It can include local frame loads and always considers summarized argument accesses. `isLoadedInDifferentReg` detects overlapping loads whose destination register differs from the store register, which is useful for deciding whether a store-to-load sequence has observable register effects.

## Dependencies
The file depends on `StackReachingUses.h` and `FrameAnalysis.h`. It uses BOLT instruction iteration, `ErrorOr` frame lookup, and LLVM debug support.

## Integration Points
This analysis complements stack-available-expression and stack-allocation analyses in stack optimization workflows. It integrates with `FrameAnalysis` both for direct frame loads and for summarized argument accesses that may represent calls or other ABI-sensitive stack reads.

## Risks
The kill rule is conservative: partial overlap does not kill a load unless the store covers the whole load. This avoids unsafe removal but can retain stale reaching uses. `AssumeEverything` in argument accesses is intentionally broad and can block optimizations. Register comparison for different-register loads depends on frame-analysis register identification.

## Test and Build Signals
Build signals are successful compilation with `FrameAnalysis` accessors and data-flow iterators. Debug output under `DEBUG_TYPE "sru"` shows killed reaching expressions. Tests should cover full and partial store/load overlap, argument accesses with explicit ranges and `AssumeEverything`, loads into same versus different registers, and control-flow joins with multiple reaching uses.
