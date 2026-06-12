# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/LowerHLFIROrderedAssignments.cpp

## Purpose

This file implements `LowerHLFIROrderedAssignments`, the pass that lowers HLFIR ordered assignment trees into FIR loops, FIR conditionals, regular `hlfir.assign`, user-defined assignment bodies, and temporary storage. Ordered assignment trees model Fortran constructs whose evaluation order matters, including `FORALL`, `WHERE`/`ELSEWHERE`, vector-subscripted assignments, pointer assignments, and user-defined assignments. The pass consumes schedules built by `ScheduleOrderedAssignments.cpp` and emits code that preserves Fortran evaluation semantics.

## Important APIs/Data Structures

`OrderedAssignmentRewriter` is the main lowering engine. It owns a `fir::FirOpBuilder`, an `mlir::IRMapping`, dominance information, a construct stack, optional current WHERE loop nest, saved temporary storage, and the current `hlfir::Run`. Its helper structs include `ValueAndCleanUp` and `LhsValueAndCleanUp`. `MaskedArrayExpr` splits WHERE expression generation into non-elemental and elemental parts using `hlfir::ElementalTree`. Temporary storage is abstracted through `fir::factory::TemporaryStorage` implementations such as `SimpleCopy`, `ArrayTemp`, `HomogeneousScalarStack`, `AnyValueStack`, `AnyAddressStack`, `AnyVariableStack`, `AnyVectorSubscriptStack`, and `SSARegister`.

## Control Flow

The rewrite entry point builds a schedule with `hlfir::buildEvaluationSchedule`, optionally erases the root for debug schedule-only testing, then calls `lower`. `lower` creates an `OrderedAssignmentRewriter`, lowers each scheduled run, cleans up saved temporaries, and erases the original root. During a run, `walk` visits only nodes required by current actions or needed to save regions. `pre`/`post` handlers create `fir.do_loop` for `hlfir.forall`, map forall indices, create `fir.if` for forall masks and WHERE masks, enter ELSEWHERE else blocks, and lower `hlfir.region_assign` by generating RHS, LHS, pointer stores, regular assignments, or cloned user-defined assignment bodies. Saved regions are materialized before use through `generateSaveEntity`, with special handling for LHS addresses and vector-subscripted designators.

## Dependencies

The pass depends on `ScheduleOrderedAssignments.h`, Fortran rank constants, FIR builder and temporary storage utilities, HLFIR tools/ops/pass declarations, MLIR liveness, dominance, IR mapping, dialect conversion, and region utilities. It also uses FIR/HLFIR helper routines for loop nests, elemental inlining, shape generation, assignment generation, and expression association.

## Integration Points

This pass is tightly coupled to the scheduler in `ScheduleOrderedAssignments.cpp`: the scheduler decides which regions must be saved and which assignments belong to each run, while this file emits the actual code. It also feeds later HLFIR-to-FIR conversion by replacing ordered-assignment-only ops with ordinary HLFIR/FIR constructs. WHERE masking integrates with `hlfir.exactly_once` semantics, and user-defined assignments integrate by cloning the assignment region after converting actual arguments to the mold argument types.

## Risks

The risk surface is high because the pass reorders, clones, saves, and cleans up expression evaluations. WHERE lowering must avoid evaluating elemental parts when masks are false, while still evaluating `hlfir.exactly_once` non-elemental parts once. Temporary storage selection depends on dominance, loop bounds, loop steps, rank limits, and whether saved values can be fetched after push. Vector-subscripted LHS lowering must save addresses, not values. Pointer assignments must store addresses instead of assigning data. The `dbgScheduleOnly` option intentionally skips codegen for scheduler testing and should not be mistaken for normal lowering behavior.

## Test/Build Signals

Tests should include FORALL bounds/indices/masks, nested FORALL, WHERE/ELSEWHERE masks, vector-subscripted LHS saves, pointer assignments, user-defined elemental and non-elemental assignments, cleanup ordering, saved RHS/LHS values across multiple runs, negative-step and non-unit-step loop temporary fallbacks, and `flang-dbg-order-assignment-schedule-only` debug output. Build signals require successful integration with temporary storage factories and the scheduler header.
