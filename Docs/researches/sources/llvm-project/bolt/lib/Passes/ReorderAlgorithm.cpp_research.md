# Research: sources/llvm-project/bolt/lib/Passes/ReorderAlgorithm.cpp

## Purpose

`ReorderAlgorithm.cpp` implements reusable basic-block layout algorithms for BOLT. These algorithms arrange blocks to improve fall-throughs, branch behavior, and cache locality based on CFG profile data.

## Important APIs/Data Structures

- `ClusterAlgorithm` stores `Clusters`, optional inter-cluster edge weights, and average cluster frequencies.
- `GreedyClusterAlgorithm::clusterBasicBlocks()` builds one-block clusters and greedily merges compatible clusters over weighted CFG edges.
- `PHGreedyClusterAlgorithm` preserves Pettis-Hansen-style source/destination tie-breaking.
- `MinBranchGreedyClusterAlgorithm` adjusts edge weights to reduce taken branches.
- `TSPReorderAlgorithm` uses dynamic programming for small TSP-style layouts.
- `ExtTSPReorderAlgorithm` calls `codelayout::computeExtTspLayout()`.
- `OptimizeReorderAlgorithm`, `OptimizeBranchReorderAlgorithm`, `OptimizeCacheReorderAlgorithm`, `ReverseReorderAlgorithm`, and `RandomClusterReorderAlgorithm` expose concrete ordering strategies.

## Control Flow

Greedy algorithms initialize a cluster per layout block, enqueue CFG edges with profile counts, sort or weight the queue, and repeatedly merge clusters when the edge source is the front cluster tail and the edge destination is the back cluster head. Incompatible or already-internal edges can be accumulated into `ClusterEdges` for later cluster ordering.

The branch and cache optimizers first form clusters, then order clusters using topological traversal, average instruction frequency, cold thresholds, or random shuffling. `TSPReorderAlgorithm` performs a bitmask DP from the entry block and appends any unvisited blocks in original order. `ExtTSPReorderAlgorithm` translates BOLT block sizes, counts, and jumps into LLVM code layout utility inputs.

## Dependencies

The file depends on `BinaryFunction`, `BinaryBasicBlock`, `FunctionLayout`, BOLT profile counts, target block-size estimation through independent code emitters, LLVM command-line options, and `llvm/Transforms/Utils/CodeLayout`.

## Integration Points

These classes are used by BOLT's function-level block reordering pass, which supplies a `BinaryFunction` and receives a `BasicBlockOrder`. The output order is later applied to function layout and branch fixing. Shared options include `--cold-threshold`, `--print-clusters`, `--bolt-seed`, and `--no-threads`.

## Risks

Most algorithms assume valid profile counts on CFG edges; missing counts trigger assertions in profiled paths. Block-size estimates can be inaccurate. Entry blocks are protected from becoming non-entry destinations, and random/cluster algorithms intentionally preserve the first cluster. Cold-threshold cache reordering mutates block execution counts to zero for cold clusters, which affects later consumers.

## Test/Build Signals

Signals include functions with valid and invalid profiles, critical CFG shapes, edge-count ties, loops, zero-count blocks, and randomized ordering with a fixed `--bolt-seed`. `--print-clusters` and debug output expose cluster composition and final cluster order.
