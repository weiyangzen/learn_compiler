# Research: sources/llvm-project/bolt/include/bolt/Passes/MCF.h

## Purpose
Declares profile-count adjustment utilities based on maximum/control-flow consistency ideas. It can equalize basic-block counts under dominance/post-dominance/loop conditions and estimate edge counts when only block counts are available.

## Important APIs/Data Structures
Free function `equalizeBBCounts(DataflowInfoManager &, BinaryFunction &)` applies SamplePGO-inspired count equalization. `EstimateEdgeCounts` is a `BinaryFunctionPass` with private per-function processing and public `runOnFunctions()`.

## Control Flow
For no-LBR profiles, `EstimateEdgeCounts` fills CFG edge counts from basic-block counts. `equalizeBBCounts` uses dominator and post-dominator analyses plus loop nesting checks to make related block counts agree.

## Dependencies
Depends on `BinaryPasses.h`, `DataflowInfoManager`, dominator/post-dominator analyses, loop information in `BinaryFunction`, and profile count fields on blocks/edges.

## Integration Points
Used after profile ingestion and before layout optimizations that rely on edge frequencies. It improves profile consistency for reorder, split, tail duplication, and profile quality consumers.

## Risks
Over-equalizing can hide real profile skew if dominance or loop-level checks are too weak. Edge estimation from block counts is inherently approximate and should not be treated as LBR-quality data.

## Test/Build Signals
Signals include populated edge counts in no-LBR mode, improved flow-conservation diagnostics, and stable block counts for dominance/post-dominance pairs in the same loop nesting level.
