# Research: sources/llvm-project/bolt/include/bolt/Core/CallGraph.h

## Purpose
`CallGraph` is a generic weighted directed graph used by BOLT to model call relationships. It stores nodes with size/sample metadata and arcs with call weights, normalized weights, and average call offsets.

## Important APIs/Data Structures
`NodeId` is a `size_t`, with `InvalidId` represented by all bits set. `Arc` stores source, destination, mutable weight, normalized weight, and average call offset, and has a custom hash. `Node` stores size, samples, predecessor IDs, and successor IDs. The graph owns a `std::vector<Node>` and an `std::unordered_set<Arc, Arc::Hash>`.

Public APIs include `addNode`, `incArcWeight`, `findArc`, node/arcs iterators, `normalizeArcWeights`, `adjustArcWeights`, `density`, and `printDot`.

## Control Flow
Clients add nodes first, then increment arc weights between node IDs. `incArcWeight` creates or updates arcs and keeps predecessor/successor lists in sync. After construction, clients can normalize or adjust arc weights, then traverse nodes/arcs or dump a DOT graph using a caller-provided label function.

## Dependencies
The header depends on LLVM `FileSystem` and `raw_ostream`, plus standard assertions, integer types, unordered sets, and vectors. DOT output uses LLVM formatting helpers available through included LLVM support headers.

## Integration Points
`BinaryFunctionCallGraph` derives from this class and maps `BinaryFunction` pointers to node IDs. `CallGraphWalker` and optimization passes can use normalized arc weights and predecessor/successor lists for bottom-up or profile-aware analyses.

## Risks
Self-arcs are documented as disallowed, so callers and `incArcWeight` behavior must preserve that invariant. `density()` divides by `Nodes.size() * Nodes.size()`, so empty graphs require care. DOT output silently returns if the file cannot be opened. Arc fields are mutable inside an unordered set, so only non-key fields should change.

## Test/Build Signals
Tests should cover node addition, duplicate arc updates, predecessor/successor consistency, hash/equality behavior, normalization, adjustment, DOT output, and edge cases such as empty or single-node graphs. Build signal comes from template instantiation of `printDot` with label lambdas.
