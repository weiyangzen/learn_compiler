# Research: sources/llvm-project/bolt/lib/Passes/PettisAndHansen.cpp

## Purpose

`PettisAndHansen.cpp` implements the Pettis-Hansen function layout clustering algorithm used by BOLT's hfsort support. It greedily merges functions connected by heavy call-graph arcs so frequently interacting functions are placed close together.

## Important APIs/Data Structures

- `pettisAndHansen(const CallGraph &Cg)` returns a density-sorted vector of `Cluster` objects.
- `ClusterArc` represents an undirected weighted connection between two live clusters.
- `ClusterArcSet` is an unordered set that deduplicates cluster-pair arcs while accumulating weights.
- `FuncCluster` maps call-graph node ids to their current cluster.
- `orderFuncs()` checks edge weights between cluster heads and tails, reversing cluster target order when that improves boundary affinity.

## Control Flow

The algorithm creates one cluster per call-graph node with samples and ignores cold zero-sample nodes. It walks call-graph arcs, filters zero-weight arcs, ignored endpoints, and self-edges, then accumulates weights between current clusters.

While weighted cluster arcs remain, it selects the heaviest arc, rejects merges that exceed `MaxClusterSize` or involve frozen clusters, orients both clusters with `orderFuncs()`, and merges the second cluster into the first. It then rewrites affected cluster arcs so neighbors of the merged-away cluster point at the survivor, updates every moved function's `FuncCluster` entry, and clears the old cluster. Finally it collects live clusters, moves them into the output vector, and sorts by `compareClustersDensity`.

## Dependencies

The implementation depends on `HFSort.h` for `CallGraph`, `Cluster`, density comparison, `MaxClusterSize`, and hash helpers. It also uses LLVM debug and formatting utilities plus standard sets and unordered maps.

## Integration Points

`ReorderFunctions.cpp` calls `pettisAndHansen(Cg)` when `--reorder-functions=pettis-hansen` is selected. The resulting clusters feed `ReorderFunctions::reorder()`, which assigns final function indices and prints call-distance stats.

## Risks

The cluster arc keys use raw `Cluster *` identity, so the cluster vector must not reallocate after pointers are captured; the code reserves `Cg.numNodes()` before filling it. The algorithm is greedy and can miss globally better layouts. Frozen clusters and max cluster size limits can leave hot arcs unmerged. Zero-sample functions are excluded entirely from Pettis-Hansen clustering and later need fallback ordering elsewhere.

## Test/Build Signals

Build coverage comes from BOLT pass compilation with hfsort enabled. Runtime signals include `--reorder-functions=pettis-hansen`, `-debug-only=hfsort` merge logs, stable handling of recursive/self arcs, and expected cluster counts and function order in reorder-function stats.
