# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/MemRefDataFlowOpt.cpp

## Purpose

This file implements a simple FIR memory data-flow optimization pass. It forwards dominating `fir.store` values into later `fir.load` operations on the same memory reference, and removes stores to local stack slots when no later load from that slot is found.

## Important APIs and data structures

The main pass is `MemDataFlowOpt`, derived from `fir::impl::MemRefDataFlowOptBase`. `fir::createMemDataFlowOptPass` constructs it.

The helper template `getSpecificUsers<OpT>` filters users of an SSA value by operation type. `LoadStoreForwarding<ReadOp, WriteOp>` encapsulates dominance-based lookup for store-to-load forwarding and dead-store detection. It stores a pointer to `mlir::DominanceInfo`.

The pass is specialized for `fir::LoadOp`, `fir::StoreOp`, and `fir::AllocaOp` inside a `mlir::func::FuncOp`.

## Control flow

`runOnOperation` retrieves dominance analysis for the function and constructs `LoadStoreForwarding<fir::LoadOp, fir::StoreOp>`.

The first function walk visits every `fir.load`. For each load, it gathers all `fir.store` users of the same memref, filters the stores to those dominating the load, chooses a nearest dominating store by eliminating candidates that dominate another candidate, replaces all uses of the load result with the stored value, and erases the load.

The second walk visits every `fir.alloca`. For each store user of the alloca result, it checks whether any load user of that store's memref is dominated by the store. If no such load exists, the store is erased.

## Dependencies

The pass depends on FIR dialect ops and types, MLIR function ops, MLIR dominance analysis, and LLVM debug logging. It is patterned after MLIR's memref data-flow optimization but specializes on direct FIR load/store operations rather than affine read/write interfaces.

## Integration points

This pass is a function pass from the Flang optimizer pass registry. It should run after basic FIR memory operations exist and before lowerings that would obscure `fir.load`, `fir.store`, and `fir.alloca`. It can make later canonicalization, dead-code elimination, and lowering simpler by reducing redundant memory traffic.

## Risks

The file explicitly notes a correctness bug: the forwarding algorithm ignores escaping references between a store and a load. If the referenced memory can be modified through aliases, calls, or other effects, replacing the load with the earlier store value can be incorrect. The dead-store removal is similarly limited because it only looks for direct load users of the same memref and does not model aliases or escaping memory.

The nearest-store heuristic also gives up silently if multiple dominating stores are not strictly ordered by dominance. It does not reason about operation order within the same block unless dominance captures the relation.

## Test and build signals

Tests should include straightforward single-block load forwarding, dominance across branches, non-forwarding when no unique nearest store exists, and the known aliasing limitation as guarded or disabled coverage if not yet fixed. Build signals are the generated pass base in `Passes.h.inc`, FIR dialect availability, and MLIR dominance analysis wiring for `func.func` passes.
