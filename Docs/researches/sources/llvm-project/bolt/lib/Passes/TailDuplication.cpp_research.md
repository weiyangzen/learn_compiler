# Research: sources/llvm-project/bolt/lib/Passes/TailDuplication.cpp

## Purpose
This file implements BOLT's `TailDuplication` pass. It duplicates selected tail blocks after predecessor blocks to reduce taken jumps, improve cache locality, and optionally enable simple constant/copy propagation across duplicated code.

## Important APIs and Data Structures
Key public pass methods are `runOnFunctions` and `runOnFunction`. Decision helpers include `shouldDuplicate`, `moderateDuplicate`, `aggressiveDuplicate`, `cacheDuplicate`, `cacheScoreImproved`, and `isInCacheLine`. Mutation happens in `duplicateBlocks`, while optional cleanup is handled by `constantAndCopyPropagate`.

Important data includes `DuplicationMode` option values, `BinaryFunction::BasicBlockOrderType`, `BinaryBasicBlock::BinaryBranchInfo`, duplicated `std::unique_ptr<BinaryBasicBlock>` blocks, execution-count counters, and byte/dynamic summary counters. Register helpers use `BitVector` clobber/use sets.

## Control Flow
`runOnFunctions` exits unless tail duplication is enabled, then iterates optimizable functions. `runOnFunction` creates an independent code emitter for threaded mode, snapshots the original layout, and scans blocks with exactly one successor. After structural checks in `shouldDuplicate`, it selects mode-specific duplication candidates. If candidates exist, it duplicates the blocks, updates statistics, optionally runs propagation, and refreshes layout indices.

Moderate mode duplicates one hot tail block when it is far enough away and small enough. Aggressive mode follows a simple successor stream until a terminal or non-fallthrough successor, avoiding jump tables and oversized duplicated byte counts. Cache mode estimates current and post-duplication block addresses and only duplicates when the weighted cache score improves, with small tails always duplicated and large/cold tails rejected.

## Dependencies
The file depends on `TailDuplication.h`, `DenseMap`, `MCRegisterInfo`, `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, target instruction helpers, and command-line options. It uses `MCCodeEmitter` estimates for cache-aware decisions and duplicated byte counts.

## Integration Points
The pass directly mutates CFG edges, branch metadata, execution counts, and function layout by inserting new basic blocks after predecessors. It relies on `BinaryFunction::insertBasicBlocks`, target builders for register replacement and instruction classification, and later layout/emission passes to serialize the changed CFG. Optional propagation can delete original move instructions after duplicated paths make replacements profitable.

## Risks
CFG and profile count updates are delicate: bad execution-count ratios or successor metadata could skew later profile-driven passes. Aggressive duplication must avoid jump tables and non-simple control flow to prevent invalid copies. Constant/copy propagation relies on conservative register-use and overwrite analysis; target aliasing mistakes could change semantics. Cache scoring is estimated and can diverge from final emitted layout.

## Test and Build Signals
Runtime signal is the `BOLT-INFO: tail duplication modified ...` summary, plus propagation deletion counts when enabled. Tests should cover all three modes, jump-table rejection, cold-tail rejection, cache-score improvement and non-improvement, execution-count adjustment, duplicated block insertion order, register propagation deletion, calls and `rep` instructions in clobber analysis, and no-op behavior when the mode is `none`.
