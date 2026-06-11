# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/WaitingOnGraph.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/WaitingOnGraph.h`
- Purpose: header-only dependency tracker for ORC symbol emission. It models emitted, pending, ready, and failed states without storing ready/failed nodes explicitly; those are supplied via `GetExternalStateFn`.
- Core types: `WaitingOnGraph<ContainerIdT, ElementIdT>`, `ElementSet`, `ContainerElementsMap`, `SuperNode`, `SuperNodeBuilder`, `SimplifyResult`, `EmitResult`, `OpRecorder`.
- Important mechanics: symbols are grouped into `SuperNode`s by identical dependency sets; `simplify` hoists intra-batch dependencies and pre-coalesces nodes; `emit` merges a simplified batch into graph state and returns newly ready/failed supernodes; `fail` propagates explicit failures through pending nodes.
- Internal data structures: `ElemToSuperNodeMap` maps `(container, element)` to owning supernode, `SuperNodeDepsMap` stores supernode-to-dependants edges, `Coalescer` canonicalizes by hashed dependency maps.
- Dependencies: LLVM ADTs (`DenseMap`, `DenseSet`, `SmallVector`, hashing, sorting) and `raw_ostream` for `validate`.
- Integration role: this is ORC’s low-level emission scheduling primitive. External code is expected to hold a mutex, pre-build local graphs with `SuperNodeBuilder`, optionally record operations through `OpRecorder`, and maintain external ready/failed state.
- Risks/study notes: correctness depends on keeping `Defs`/`Deps` and `ElemToPendingSN` synchronized; `processReadyOrFailed` conditionally unmaps defs, so mapping ownership is delicate; `propagateDeps` computes transitive closure iteratively and may be costly on dense graphs; `validate` is useful for invariants like “pending nodes must have non-empty deps”.
