# Research: sources/llvm-project/bolt/include/bolt/Passes/HFSort.h

## Purpose
Defines data structures and entry points for HFSort and related call-graph-based function clustering algorithms. These algorithms order functions by hotness and call affinity to improve code locality.

## Important APIs/Data Structures
`Cluster` contains target function node ids, sample count, size, density, frozen state, and an optional cluster id. Constants `MaxClusterSize` and `HugePageSize` bound clustering. Free functions `clusterize`, `pettisAndHansen`, and `randomClusters` produce ordered clusters from a `CallGraph`.

## Control Flow
Algorithms consume a weighted `CallGraph`, initialize clusters from nodes, repeatedly merge or order clusters according to density/call weights/selected heuristic, and return a vector used by function-reordering passes.

## Dependencies
Depends on `bolt/Core/CallGraph.h`, C++ vectors/strings, and profile-derived node and edge weights already attached to the call graph.

## Integration Points
`ReorderFunctions` selects HFSort, Pettis-Hansen, random, or related clustering modes and then maps clusters to function layout indices. Huge-page-related constants also connect to hot-code placement policy.

## Risks
Cluster quality depends on profile quality and call graph completeness. Large functions or frozen clusters can limit beneficial merges, and random clustering is intentionally nondeterministic unless the implementation fixes the seed.

## Test/Build Signals
Signals include deterministic cluster contents for fixed profile and heuristic, density ordering matching expectations, function order changes in `reorder-functions`, and improved or at least stable locality metrics in layout tests.
