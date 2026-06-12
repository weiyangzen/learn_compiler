# Research: sources/llvm-project/flang/include/flang/Lower/StatementContext.h

## Purpose
`StatementContext.h` defines a cleanup manager used during lowering to ensure temporary allocations and finalization actions are emitted at the correct statement or construct boundary.

## Important APIs/Data Structures
- `StatementContext` owns a stack of optional cleanup-function chains.
- `pushScope`, `attachCleanup`, `finalizeAndKeep`, `finalizeAndReset`, `pop`, and `finalizeAndPop` manage nested cleanup scopes.
- `hasCode` reports whether any cleanup exists.
- `genCleanUpInRegionIfAny` emits cleanup into an MLIR region when needed.

## Control Flow
Construction creates an initial cleanup scope unless cleanup is prohibited. `attachCleanup` composes new cleanup before older cleanup for the current scope. Finalization can run without clearing, run and clear, or run and pop. The destructor finalizes and pops any remaining scope and asserts the stack is empty.

## Dependencies
The header uses LLVM STL extras/small vectors, standard functional/optional, and forward declarations for MLIR regions/locations and FIR builder.

## Integration Points
Expression and statement lowering attach cleanups for heap temporaries, derived-type finalization, stack management, and construct-level cleanup. Iteration-space lowering stores statement contexts for WHERE/FORALL lifetimes.

## Risks
Cleanup ordering is intentionally LIFO-like through function composition; changing it can break temporary lifetime semantics. Forgetting explicit sub-scope finalization can leave destructor-time cleanup insertion at the wrong point or trigger assertions.

## Test/Build Signals
Tests should exercise temporary cleanup in expressions, nested scopes, early exits, region cleanup generation, and contexts with cleanup prohibited. Assertions help catch invalid push/finalize usage in debug builds.
