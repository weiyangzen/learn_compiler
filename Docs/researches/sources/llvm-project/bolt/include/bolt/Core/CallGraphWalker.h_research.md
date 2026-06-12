# Research: sources/llvm-project/bolt/include/bolt/Core/CallGraphWalker.h

## Purpose
`CallGraphWalker` performs a bottom-up traversal over a `BinaryFunctionCallGraph`. It is intended for analyses where a function's property depends on callee properties and cycles may require repeated visits until convergence.

## Important APIs/Data Structures
The class stores a reference to `BinaryFunctionCallGraph`, a `std::deque<BinaryFunction *>` traversal order, and a vector of visitor callbacks. `CallbackTy` is `std::function<bool(BinaryFunction *)>`, where `true` means the visitor changed its tracked state.

## Control Flow
Clients construct the walker, register one or more visitors, and call `walk`. `walk` builds or obtains traversal order and invokes `traverseCG`. For cycles, functions can be revisited while registered visitors continue reporting changes; convergence depends on callbacks eventually returning false.

## Dependencies
The header depends on `deque`, `functional`, and `vector`, and forward-declares `BinaryFunction` and `BinaryFunctionCallGraph`.

## Integration Points
The walker consumes the call graph produced by `buildCallGraph`. BOLT interprocedural analyses can register callbacks that propagate facts from callees to callers, such as summary flags, reachability, or cost/model information.

## Risks
A visitor that does not converge can make the traversal never finish. Callback side effects must be safe for repeated visits, especially in cycles. Traversal order quality depends on `BinaryFunctionCallGraph::buildTraversalOrder`.

## Test/Build Signals
Tests should cover acyclic bottom-up propagation, cyclic convergence, multiple visitors, and a graph with disconnected components. Build signal is successful compilation of clients registering `std::function<bool(BinaryFunction *)>` visitors.
