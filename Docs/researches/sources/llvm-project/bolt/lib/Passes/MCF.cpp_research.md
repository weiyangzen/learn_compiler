# Research: sources/llvm-project/bolt/lib/Passes/MCF.cpp

## Purpose

`MCF.cpp` implements edge-count estimation for functions that have basic-block profile counts but lack complete edge counts. Despite the file banner mentioning minimum-cost flow, this implementation uses BOLT heuristics to infer branch counts from relative hotness, optional iterative solving, and optional basic-block count equalization.

## Important APIs/Data Structures

The main pass APIs are `EstimateEdgeCounts::runOnFunction` and `runOnFunctions`. Supporting functions include `computeEdgeWeights`, `recalculateBBCounts`, `guessEdgeByRelHotness`, `guessPredEdgeCounts`, `guessSuccEdgeCounts`, `guessEdgeByIterativeApproach`, `createLoopNestLevelMap`, and `equalizeBBCounts`.

`EdgeWeightMap` is a `DenseMap` keyed by source/destination basic-block pairs with double weights. `ArcSet` tracks inferred edges in the iterative approach. `equalizeBBCounts` uses equivalence classes of basic blocks based on dominance, post-dominance, and loop nesting. The hidden `iterative-guess` option selects the iterative approach; external `opts::EqualizeBBCounts` enables equalization.

## Control Flow

`runOnFunctions` first checks whether any binary function has `PF_BASIC` profile flags. If none do, it exits. Otherwise it runs over functions whose profile flags are exactly `PF_BASIC`.

`runOnFunction` computes predecessor and successor edge weights unless iterative guessing is enabled. If basic-block equalization is requested, it builds `DataflowInfoManager` for dominator and post-dominator analyses and calls `equalizeBBCounts`. It then either calls `guessEdgeByIterativeApproach` or `guessEdgeByRelHotness`, followed by `recalculateBBCounts` to ensure block counts are at least the sum of incoming edge counts.

The relative-hotness heuristic computes edge weights using child execution counts, special handling for critical edges, and self-loop adjustments. It assigns predecessor edge counts proportional to predecessor hotness relative to the destination block. The iterative heuristic repeatedly solves any node with exactly one unknown predecessor or successor edge, then assigns remaining unknowns to half of the min(source count, destination count).

`equalizeBBCounts` groups blocks that dominate and post-dominate each other within the same innermost loop, then raises every block in an equivalence class to the maximum count in that class.

## Dependencies

The file includes `MCF.h`, `BinaryFunction.h`, `ParallelUtilities.h`, `DataflowInfoManager.h`, `CommandLineOpts.h`, LLVM dense maps/STL extras/command-line support, and standard algorithms/vectors. It relies on graph traits for forward and inverse CFG traversal, dominator and post-dominator analysis, loop info, instruction-to-basic-block mapping, branch-info mutation, and BOLT profile flags.

## Integration Points

The pass mutates `BinaryBasicBlock::BinaryBranchInfo::Count` and may raise basic-block execution counts. It is intended to prepare better edge profiles for downstream layout and optimization passes when only block counts are available. It runs in parallel with `SP_BB_QUADRATIC` scheduling and has debug dumps around equalization.

## Risks

The estimates are heuristic and can be wrong for critical edges, self loops, irreducible control flow, or inconsistent input counts. `equalizeBBCounts` relies on instruction-level dominator APIs but collapses them to block-level equivalence classes, so imprecise CFG or loop info can over-equalize counts. The iterative fallback assigns rough half-min counts for unresolved edges, which can distort branch probabilities. `recalculateBBCounts` only enforces incoming-edge consistency by default.

## Test/Build Signals

There is no normal info output on success. Debug builds can print before/after function dumps for equalization. Tests should check PF_BASIC gating, relative-hotness inference, critical-edge weighting, self-loop handling, iterative one-unknown solving, fallback unresolved-edge counts, basic-block count recalculation, and equalization with same-loop dominate/post-dominate blocks.

