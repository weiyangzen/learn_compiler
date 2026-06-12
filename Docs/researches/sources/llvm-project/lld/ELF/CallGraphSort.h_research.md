# Research: sources/llvm-project/lld/ELF/CallGraphSort.h

## Purpose

This header declares the ELF call-graph profile section-ordering entry point. It gives other linker components a compact API for computing an order map from call graph profile data stored in the linker context.

## Important APIs/data structures

The sole public function is `llvm::DenseMap<const InputSectionBase *, int> computeCallGraphProfileOrder(Ctx &);`.

The header forward-declares `Ctx` and `InputSectionBase` and includes `llvm/ADT/DenseMap.h`. The returned map associates input sections with integer order keys used by later section layout code.

## Control flow

The header contains no implementation logic. Control passes to `CallGraphSort.cpp`, where the function chooses between C3/HFSort and Cache-Directed Sort based on `ctx.arg.callGraphProfileSort`.

## Dependencies

This header’s direct dependency is LLVM `DenseMap`. It intentionally avoids including the full context and section definitions to keep compile dependencies low. Implementation dependencies are isolated in `CallGraphSort.cpp`.

## Integration points

ELF layout code can include this header and call `computeCallGraphProfileOrder` after call graph profile data has been parsed into `Ctx::arg.callGraphProfile`. The return type matches the order-map shape used by other section-ordering passes.

## Risks

The API assumes the context already contains valid profile edges and selected sort policy. It has no way to express errors or partial profile coverage directly; diagnostics and fallback behavior must be handled by the implementation and caller.

## Test/build signals

Build coverage comes from compiling `CallGraphSort.cpp` and any callers. Functional tests should verify that the declared API is wired into callgraph-profile options and that returned order values affect final section layout.
