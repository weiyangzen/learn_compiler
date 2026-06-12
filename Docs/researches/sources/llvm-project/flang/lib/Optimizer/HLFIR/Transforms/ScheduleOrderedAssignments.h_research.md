# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/ScheduleOrderedAssignments.h

## Purpose

This header declares the scheduling interface used by HLFIR lowering to evaluate ordered assignment trees safely and with as few temporaries as possible. The covered trees model Fortran constructs whose semantics constrain evaluation order or require old values to be preserved, including `forall`, `where`, user-defined assignments, and assignments involving vector-subscripted entities.

The central contract is that `buildEvaluationSchedule` analyzes an `hlfir::OrderedAssignmentTreeOpInterface` root and returns an ordered list of runs. Each run represents work that can be lowered into the same loop nest without violating memory dependencies.

## Important APIs/Data Structures

- `hlfir::ElementalTree` records a set of `hlfir::ElementalOpInterface` operations that belong to the same elemental tree. It exposes `buildElementalTree`, `contains`, and `isOrdered` so scheduling can distinguish element-by-element accesses aligned with the ordered assignment iteration space from ordinary effects.
- `hlfir::SaveEntity` identifies a yielding region whose value must be fully evaluated and saved before later assignment work. `getSavedValue()` returns the `hlfir.yield` operand representing the value to materialize.
- `hlfir::DetailedEffectInstance` wraps `mlir::MemoryEffects::EffectInstance` and optionally tracks an `orderedElementalEffectOn` value. The extra value marks array effects that happen one element at a time in the ordered array order.
- `hlfir::Run` groups actions that are legal to evaluate in one loop nest. Its `Action` variant is either `hlfir::RegionAssignOp` or `SaveEntity`, and it carries the run's `memoryEffects`.
- `hlfir::Schedule` is `std::list<Run>`, preserving evaluation order while allowing run insertion/reordering strategies in the implementation.
- `buildEvaluationSchedule(hlfir::OrderedAssignmentTreeOpInterface root, bool tryFusingAssignments)` is the public scheduling entry point.

## Control Flow

The header documents the intended lowering flow with a `forall` example. If the scheduler cannot prove that the RHS array and LHS array do not overlap, it emits two runs: first a `SaveEntity` action to evaluate and store all RHS values, then a `RegionAssignOp` action to perform the assignments from saved values. If alias analysis proves there is no conflicting overlap, it emits one run containing only the assignment action, allowing a single loop nest.

`tryFusingAssignments` lets callers request fusing compatible `forall` and `where` assignments into the same loop nests. The scheduler still uses memory effects as the safety gate; fusion is an optimization, not a semantic relaxation.

## Dependencies

This header directly depends on HLFIR operation definitions via `flang/Optimizer/HLFIR/HLFIROps.h`, MLIR side-effect modeling via `mlir/Interfaces/SideEffectInterfaces.h`, and LLVM/standard containers such as `llvm::SmallVector`, `std::optional`, `std::variant`, and `std::list`.

## Integration Points

The primary consumers are ordered-assignment lowering transforms that need a precomputed execution plan before emitting loops and temporaries. The schedule format is intentionally close to lowering: a run maps to a loop nest, a `SaveEntity` maps to temporary creation/fill/use, and a `RegionAssignOp` maps to evaluating assignment regions.

`DetailedEffectInstance` integrates the HLFIR-specific notion of ordered elemental access with MLIR's general memory effect framework. That lets later analysis distinguish a whole-array read/write from an elementwise read/write that is aligned with the ordered assignment iteration.

## Risks

The correctness risk is aliasing. If effects are under-modeled, the scheduler could fuse or reorder assignments and observe newly written values where Fortran requires old values. If effects are over-conservative, compilation remains correct but creates extra temporaries and loop nests.

The `ElementalTree::isOrdered` optional result implies that some operations may not be classified. Callers must treat unknown ordering conservatively. `SaveEntity` also assumes the yielded value can be materialized for the full iteration space; lowering must preserve type parameters, lifetimes, and cleanup.

## Test/Build Signals

This header itself contributes declarations only, so build coverage comes from compiling the implementation and all users of `buildEvaluationSchedule`. Useful behavioral tests are HLFIR/Fortran lowering tests for overlapping `forall`/`where` assignments, vector subscripts, user-defined assignment, and cases where fusion is expected versus cases where a saved temporary is required.
