# Research: sources/llvm-project/bolt/lib/Core/CallGraphWalker.cpp

## Purpose

This file implements `CallGraphWalker`, a small fixed-point traversal engine over BOLT's `BinaryFunctionCallGraph`. It runs registered visitors over functions in call-graph traversal order and requeues callers whenever a visitor reports that a callee-side fact changed.

## Important APIs and Data Structures

- `CallGraphWalker::walk()` builds `TopologicalCGOrder` with `CG.buildTraversalOrder()` and starts traversal.
- `CallGraphWalker::traverseCG()` owns the worklist algorithm.
- `Visitors` is a list of callback functions returning `bool`; `true` means the visited function changed and its predecessors should be revisited.
- `std::queue<BinaryFunction *> Queue` is the active worklist.
- `std::set<BinaryFunction *> InQueue` prevents duplicate queued functions.
- `CallGraph::NodeId`, `CG.getNodeId`, `CG.predecessors`, and `CG.nodeIdToFunc` bridge between graph nodes and `BinaryFunction` pointers.

## Control Flow

`walk()` asks the call graph for a traversal order, stores it, and calls `traverseCG()`. `traverseCG()` seeds every function into the queue and set, then processes functions FIFO. For each popped function, every visitor is called and their return values are ORed into `Changed`. If any visitor reports a change, all predecessor caller functions are enqueued unless already present. The loop ends when no changed callee has a caller left to revisit.

## Dependencies

The implementation depends on `bolt/Core/CallGraphWalker.h`, `bolt/Core/BinaryFunctionCallGraph.h`, LLVM command-line state for `opts::TimeOpts`, and `llvm::NamedRegionTimer` for optional timing. Standard `queue` and `set` provide deterministic worklist storage and duplicate suppression.

## Integration Points

Passes that need interprocedural propagation can register visitors and rely on the walker to push changes from callees back to callers. The traversal order comes from `BinaryFunctionCallGraph`, so SCC handling and initial ordering policy are delegated to the graph implementation. Timing appears under the `"CG Traversal"` region when `-time-opts` is enabled.

## Risks

Visitor callbacks must be monotonic or eventually stable; a callback that keeps returning `true` can cause repeated caller requeues and long or non-terminating runs. The queue stores raw `BinaryFunction *` values and assumes the call graph and function map remain stable during traversal. Because predecessor requeueing is caller-only, this is suited to backward propagation; forward propagation would need a different successor policy.

## Test and Build Signals

Build coverage comes from compiling BOLT Core with `CallGraphWalker.h` declarations matching the two implemented methods. Behavioral tests should exercise a graph where a callee visitor change causes exactly its callers to be revisited, and a stable visitor converges without duplicate queue entries. Timer output can be checked indirectly with `-time-opts`.
