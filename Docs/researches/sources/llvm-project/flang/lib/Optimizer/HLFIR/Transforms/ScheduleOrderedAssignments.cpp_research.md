# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/ScheduleOrderedAssignments.cpp

## Purpose

This file implements the scheduling analysis for HLFIR ordered assignment trees. It decides which expression regions must be evaluated and saved before assignments, and groups assignment evaluations into ordered runs that preserve Fortran semantics while allowing safe fusion. It does not emit lowering code itself; instead it builds an `hlfir::Schedule` consumed by `LowerHLFIROrderedAssignments.cpp`.

## Important APIs/Data Structures

`hlfir::ElementalTree` records elemental operations reachable from a region terminator and whether each is applied in order. `hlfir::DetailedEffectInstance` wraps MLIR memory effects and optionally records the ordered elemental array associated with an effect. `Scheduler` is the central scheduling class; it tracks assignment effects, assignment-evaluation effects, parent evaluation effects, independent evaluation group effects, region save states, pending aligned regions, and the output schedule. `ConflictKind` distinguishes no conflict, aligned conflict, and arbitrary conflict.

## Control Flow

`buildEvaluationSchedule` gathers `hlfir.region_assign` nodes in execution order, then for each assignment calls `Scheduler::startSchedulingAssignment`, analyzes parent leaf regions in Fortran execution order, analyzes RHS and sometimes LHS regions, and finishes the assignment. Memory effects are gathered by walking regions recursively, with special handling for FORALL purity, recursive-memory-effect operations, unknown effects, forall indices, and in-order elemental designates. Conflict detection follows `hlfir.designate`/`hlfir.declare` storage sources, uses FIR alias analysis, and can classify identical/disjoint/aligned array section effects using `fir::ArraySectionAnalyzer`. The scheduler emits `hlfir::SaveEntity` actions before assignments when a region has writes, conflicts with assignment writes, may conflict with other evaluations, or must be retroactively saved after an aligned modification.

## Dependencies

The file depends on `ScheduleOrderedAssignments.h`, FIR alias and array-section analysis, FIR builder/TODO utilities, FIR variable interfaces, FIR context support, MLIR operation support, LLVM small sets, and LLVM debug streams. It also depends on HLFIR ordered-assignment interfaces and operations declared by the included header.

## Integration Points

The public integration point is `hlfir::buildEvaluationSchedule(root, tryFusingAssignments)`, plus helper APIs such as `ElementalTree::buildElementalTree` and `SaveEntity::getSavedValue`. `LowerHLFIROrderedAssignments.cpp` consumes the resulting runs and actions. Debug logging helpers produce deterministic paths for regions and nodes, supporting schedule-only tests through the lowering pass debug option.

## Risks

The scheduler is conservative but correctness-critical. Unknown memory effects become broad read/write effects. FORALL handling intentionally disables some array-access precision because FORALL iteration spaces complicate disjointness reasoning. The aligned conflict classification depends on in-order elemental access and array-section analysis; misclassifying an arbitrary dependency as aligned could change loop-carried semantics. Retroactive saves are subtle because a parent region can be modified in one run and only later discovered to be needed. Fusion is enabled only when previous run effects are proven non-conflicting with current assignment and parent/evaluation effects.

## Test/Build Signals

Tests should verify schedules for WHERE and FORALL assignments, parent mask/control saves, RHS/LHS conflicts, user-defined assignment effects, aligned elemental dependencies, retroactive saves, run fusion enabled/disabled, unknown-effect conservatism, and debug output paths. Build signals include successful compilation against the scheduler header and all HLFIR ordered-assignment interfaces.
