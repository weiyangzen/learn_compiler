# Research: sources/llvm-project/bolt/lib/Passes/HFSort.cpp

## Purpose
`HFSort.cpp` implements the HFSort clustering algorithm used for function ordering based on hotness and call affinity. It groups frequently connected functions into clusters while respecting size and density heuristics.

## Important APIs/Data Structures
- `Cluster` stores target node ids, total samples, total size, density, frozen state, and merge operations.
- `clusterize(const CallGraph &Cg)` implements HFSort-style clustering.
- `randomClusters(const CallGraph &Cg)` provides randomized size-compatible cluster merging.
- `CallGraph`, `Node`, `Arc`, and `NodeId` provide function sizes, samples, predecessor lists, and normalized arc weights.
- Constants include `FrozenPages`, `MinArcProbability`, and `CallerDegradeFactor`.

## Control Flow
`clusterize` creates one cluster for each sampled function, optionally freezes the hottest/densest initial page budget, maps each function to its current cluster, and sorts functions by density. For each function, it finds the predecessor with the strongest normalized arc, checks minimum probability, ignores unavailable/same/frozen clusters, enforces `MaxClusterSize`, and rejects merges that degrade caller-cluster density too much. Remaining live clusters are collected in original representative order and then sorted by density.

## Dependencies
The file depends on `HFSort.h` definitions, LLVM sorting/debug/format utilities, and `CallGraph` APIs. It uses `HugePageSize` and `MaxClusterSize` from the pass interface.

## Integration Points
The produced `Cluster` list feeds function reordering logic elsewhere in BOLT. The algorithm is profile-driven and complements block-level reordering by improving interprocedural locality.

## Risks
- Functions without samples are omitted from clustering.
- `FrozenPages` is currently zero, so freezing is effectively disabled unless changed.
- Merge heuristics are approximate and can be sensitive to size/sample accuracy.
- `randomClusters` uses `std::rand`, so deterministic behavior depends on external seeding.

## Test/Build Signals
Tests should cover cluster creation, best-predecessor selection, arc probability threshold, max cluster size rejection, density-degradation rejection, omitted zero-sample nodes, stable target ordering after merges, and random cluster size constraints. Build coverage is through `LLVMBOLTPasses`.
