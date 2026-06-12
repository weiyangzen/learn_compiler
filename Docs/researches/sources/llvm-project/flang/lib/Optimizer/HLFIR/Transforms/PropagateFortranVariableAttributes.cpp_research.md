# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/PropagateFortranVariableAttributes.cpp

## Purpose

This file implements `PropagateFortranVariableAttributes`, a pass that propagates Fortran variable flags through HLFIR/FIR view operations. Its current concrete behavior is propagation of the `contiguous` attribute from known-contiguous allocations or variable ops through conversions, embox/rebox operations, `hlfir.declare`, and continuity-preserving `hlfir.designate` operations. The pass may be run repeatedly after transformations that expose new propagation opportunities.

## Important APIs/Data Structures

`Propagator` owns the propagation algorithm. `isContiguous` treats non-box `fir.alloca` and `fir.allocmem` results as contiguous and otherwise asks `fir::FortranVariableOpInterface`/`hlfir::Entity` whether the operation is simply contiguous. `setContiguousAttr` updates a `fir::FortranVariableOpInterface` by OR-ing in `fir::FortranVariableFlagsEnum::contiguous`. `process` performs a worklist walk through uses and recognizes `hlfir::DeclareOp`, `hlfir::DesignateOp`, `fir::ConvertOp`, `fir::EmboxOp`, and `fir::ReboxOp`.

## Control Flow

`runOnOperation` walks the current operation preorder and calls `propagator.process` for every operation. `process` returns immediately unless the starting op is contiguous. It then pushes the op onto a worklist, scans each use, and either sets the contiguous flag on variable-interface users or continues through view operations. For `hlfir.designate`, it additionally requires `hlfir::designatePreservesContinuity`. For `fir.rebox`, it requires `fir::reboxPreservesContinuity`. Attribute setting is not recursively followed immediately for the same user; the surrounding preorder walk can process the newly marked operation later.

## Dependencies

The file depends on HLFIR builder tools, FIR op support helpers, the HLFIR dialect and ops, generated HLFIR pass declarations, FIR variable interfaces, and LLVM type switching/debug support. It relies on continuity predicates implemented outside this file: `hlfir::designatePreservesContinuity`, `fir::reboxPreservesContinuity`, and `hlfir::Entity::isSimplyContiguous`.

## Integration Points

The pass provides metadata refinement for later analyses and transformations that care about contiguity, such as copy-in optimization, assignment lowering, and descriptor/view simplification. Because it only mutates Fortran variable attributes and does not rewrite control flow, it is cheap and can be scheduled after inlining, constant propagation, or designator simplification.

## Risks

Over-propagating contiguity would be a correctness bug for array slices and reboxes, so the pass delegates to preservation predicates for designates and reboxes. Under-propagation is possible because unsupported view operations stop the worklist. Allocations of `fir.box` are explicitly excluded from automatic contiguity because the descriptor target may not be contiguous. Repeated application may expose more attributes but should remain monotonic because it only ORs flags.

## Test/Build Signals

Tests should show contiguity propagation from raw allocations through declare/designate, through convert and embox, and through rebox only when preservation holds. They should also show no propagation through non-continuity-preserving designators, box allocations, and unrelated users. Build signals require FIR variable interface support and HLFIR continuity helpers.
