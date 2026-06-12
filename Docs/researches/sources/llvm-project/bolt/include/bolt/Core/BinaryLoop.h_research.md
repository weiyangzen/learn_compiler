# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryLoop.h

## Purpose
This header adapts LLVM's generic loop analysis infrastructure to BOLT `BinaryBasicBlock` CFGs. It represents loops and loop summaries for binary functions.

## Important APIs/Data Structures
`BinaryLoop` derives from `LoopBase<BinaryBasicBlock, BinaryLoop>` and adds `TotalBackEdgeCount`, `EntryCount`, and `ExitCount`. `BinaryLoopInfo` derives from `LoopInfoBase<BinaryBasicBlock, BinaryLoop>` and adds summary counters: `OuterLoops`, `TotalLoops`, and `MaximumDepth`.

## Control Flow
`BinaryFunction::calculateLoopInfo` can populate `BinaryLoopInfo` for a CFG. `LoopBase` provides most traversal and membership APIs, while BOLT-specific counters can record profile or structure summaries after loop discovery.

## Dependencies
The file depends on `llvm/Support/GenericLoopInfo.h` and forward-declares `BinaryBasicBlock`. It relies on the BOLT CFG graph traits defined for basic blocks and functions.

## Integration Points
`BinaryFunction` stores loop info in `BLI` and exposes `hasLoopInfo`, `getLoopInfo`, `isLoopFree`, and `printLoopInfo`. Optimization passes can use loop structure and counts when deciding layout or transformations.

## Risks
The counters are public and not automatically maintained by `LoopBase`; the analysis that computes them must keep them consistent. Loop info becomes stale after CFG mutations. Entry/exit/backedge counts require profile data to be meaningful.

## Test/Build Signals
Tests should construct CFGs with no loops, simple loops, nested loops, and multiple backedges, then validate loop membership and summary counters. Build signal is successful compilation of `BinaryFunction` loop-analysis users.
