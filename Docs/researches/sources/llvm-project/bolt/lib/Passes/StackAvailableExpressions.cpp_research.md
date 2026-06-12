# Research: sources/llvm-project/bolt/lib/Passes/StackAvailableExpressions.cpp

## Purpose
This file implements `StackAvailableExpressions`, an available-expressions data-flow analysis over simple stores to stack frame positions. It supports stack load/store optimization by identifying stores that are available at each program point and killing them when a later instruction overwrites the stack bytes or clobbers the stored source value.

## Important APIs and Data Structures
The class constructor receives `RegAnalysis`, `FrameAnalysis`, and a `BinaryFunction`. `preflight` builds the expression universe from simple stack stores reported by `FrameAnalysis`. `doesXKillsY` determines whether instruction `X` invalidates tracked store `Y`. Transfer state is a `BitVector` over expression indices.

Important data structures are `FrameIndexEntry` for frame access metadata, register clobber bit vectors from `RegAnalysis`, and the expression-index maps inherited from the data-flow base.

## Control Flow
The analysis initializes entry blocks with an empty set and other blocks or points with the full set, then intersects predecessor states in `doConfluence`, matching classical available-expression analysis. `computeNext` iterates over currently available stores, kills those invalidated by the current instruction, then generates the current instruction if it is a simple stack store.

`doesXKillsY` first checks stack memory overlap: store-to-store overlap kills, while a redundant simple load from the same frame slot does not. It then compares clobber sets. For a tracked stack store, the relevant clobber for the stored value is the store source register when available, rather than the destination memory side effect.

## Dependencies
The file depends on `StackAvailableExpressions.h`, `FrameAnalysis.h`, `RegAnalysis.h`, `MCRegisterInfo`, `BinaryFunction`, and target-aware register and frame access analysis.

## Integration Points
Consumers can query available stack stores to reason about redundant stack loads, store forwarding, or stack-slot value propagation. The analysis integrates tightly with `FrameAnalysis` for memory region identity and with `RegAnalysis` for source-register validity across intervening instructions.

## Risks
The analysis only tracks simple stores with recognized frame indices. Complex addressing, indexed accesses, unknown aliasing, or incomplete clobber information can make results incomplete. Register alias handling depends on `RegAnalysis` and target metadata. Incorrect overlap checks would risk treating stale stack data as available.

## Test and Build Signals
Build success requires the frame and register analysis interfaces to provide the expected APIs. Debug output under `DEBUG_TYPE "sae"` traces kill decisions. Tests should cover intersecting control-flow joins, overlapping and non-overlapping stack stores, load redundancy checks, source-register clobbers, calls or instructions with broad clobber sets, and unrecognized frame accesses.
