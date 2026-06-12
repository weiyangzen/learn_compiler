# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryFunctionCallGraph.h

## Purpose
`BinaryFunctionCallGraph` specializes the generic BOLT `CallGraph` for `BinaryFunction` nodes. It maps functions to numeric graph node IDs and provides a builder for call graphs derived from a `BinaryContext`.

## Important APIs/Data Structures
The class extends `CallGraph` and adds `FuncToNodeId`, a map from `const BinaryFunction *` to `NodeId`, plus `Funcs`, a vector indexed by node ID. Public APIs include `maybeGetNodeId`, `getNodeId`, `nodeIdToFunc`, `addNode`, and `buildTraversalOrder`. The file also defines `CgFilterFunction`, `NoFilter`, and `buildCallGraph`.

## Control Flow
Graph construction iterates `BinaryContext` functions, filters them if requested, creates nodes with size/sample metadata, then adds arcs based on call relationships and construction flags. Traversal order can then be computed for downstream passes. The builder can include or ignore split/cold calls, derive graph data from perf/profile information, choose hot/split sizes, weight edges by call counts, and optionally ignore recursive calls.

## Dependencies
The header depends on `BinaryContext.h`, generic `CallGraph.h`, `deque`, `functional`, and `unordered_map`. It forward-declares `BinaryFunction` but also uses the binary function list type from `BinaryContext`.

## Integration Points
`CallGraphWalker` consumes `BinaryFunctionCallGraph` for bottom-up traversals. Optimization passes can build graphs from `BinaryContext` to drive ordering, inlining-like analyses, call-site propagation, or profile-sensitive decisions.

## Risks
Node IDs are only valid for functions added to the graph; `getNodeId` asserts if a filtered/missing function is queried. Construction flags materially change graph semantics, especially split-call inclusion and profile-derived edge weights. Recursive-call handling can affect traversal and convergence behavior.

## Test/Build Signals
Validation should cover node/function round-trips, filtered functions, split-call inclusion/exclusion, edge count weighting, recursion filtering, and traversal order construction. Build signal is successful compilation of passes that call `buildCallGraph`.
