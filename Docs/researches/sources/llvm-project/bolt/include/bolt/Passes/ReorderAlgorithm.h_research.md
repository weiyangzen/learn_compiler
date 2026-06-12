# Research: sources/llvm-project/bolt/include/bolt/Passes/ReorderAlgorithm.h

## Purpose
Defines interfaces and concrete strategies for basic-block clustering and reordering inside a `BinaryFunction`. Algorithms target fallthrough creation, branch prediction, cache locality, or experimental orderings.

## Important APIs/Data Structures
`ClusterAlgorithm` owns clusters, cluster edge weights, and average frequencies. `GreedyClusterAlgorithm` defines edge queues and BB-to-cluster mapping. Concrete classes include `PHGreedyClusterAlgorithm`, `MinBranchGreedyClusterAlgorithm`, `TSPReorderAlgorithm`, `Optimize*` variants, `ExtTSPReorderAlgorithm`, `ReverseReorderAlgorithm`, and `RandomClusterReorderAlgorithm`.

## Control Flow
A reorder algorithm may first cluster blocks, optionally compute inter-cluster edges or average frequencies, then write a new `BinaryFunction::BasicBlockOrderType`. Greedy algorithms initialize and adjust edge queues while merging compatible clusters.

## Dependencies
Depends on `BinaryFunction`, profile counts on blocks/edges, `raw_ostream` for diagnostics, and standard containers/smart pointers.

## Integration Points
Used by BOLT's basic block reordering pass implementation. It feeds final function layout decisions, which later affect branch relaxation, splitting, and code emission.

## Risks
Different objectives conflict: minimizing offsets, improving not-taken prediction, and separating hot/cold blocks can produce different orders. TSP is exponential and should be limited to small functions.

## Test/Build Signals
Signals include expected cluster prints, deterministic orders for deterministic algorithms, valid block orders covering each block exactly once, and profile-guided fallthrough improvements.
