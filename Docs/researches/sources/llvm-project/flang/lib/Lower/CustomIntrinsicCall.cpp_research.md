# Research: sources/llvm-project/flang/lib/Lower/CustomIntrinsicCall.cpp

## Purpose

`CustomIntrinsicCall.cpp` handles intrinsic calls whose optional-argument behavior cannot be delegated directly to the generic intrinsic builder. It recognizes special cases for `min`, `max`, `ishftc`, and `associated`, prepares their arguments with custom optional handling, and lowers them into FIR while preserving Fortran semantics for dynamically absent optional actual arguments.

The file is intentionally narrow. Most intrinsic calls still go through `fir::genIntrinsicCall`; this file wraps that path only when argument presence must affect lowering in an intrinsic-specific way.

## Important APIs and Data Structures

- `Fortran::lower::intrinsicRequiresCustomOptionalHandling(...)`: returns true for supported custom cases.
- `Fortran::lower::genIntrinsicCall(...)`: wrapper around `fir::genIntrinsicCall` that registers `fir::FreeMemOp` cleanup in `StatementContext` when the intrinsic builder returns heap storage.
- `Fortran::lower::prepareCustomIntrinsicArgument(...)`: tells the generic call-lowering framework which actuals need optional-presence preparation and which can be lowered normally.
- `Fortran::lower::lowerCustomIntrinsic(...)`: dispatches to the specialized lowering routine.
- `OperandPrepare`, `OperandPrepareAs`, `OperandPresent`, and `OperandGetter`: callback types used to coordinate this custom lowering with the surrounding intrinsic-call preparation machinery.

Important helpers are `isMinOrMaxWithDynamicallyOptionalArg`, `isIshftcWithDynamicallyOptionalArg`, `isAssociatedWithDynamicallyOptionalArg`, `prepareMinOrMaxArguments`, `lowerMinOrMax`, `prepareIshftcArguments`, `lowerIshftc`, `prepareAssociatedArguments`, and `lowerAssociated`.

## Control Flow

Detection first inspects the intrinsic name and `ProcedureRef` arguments. `min` and `max` require custom handling only when there are more than two arguments and a later argument may be dynamically absent. `ishftc` requires it when the third `SIZE` argument may be absent. `associated` requires it when `TARGET` is an optional symbol.

Argument preparation mirrors each intrinsic's semantics. `min`/`max` lower the first two arguments as required value arguments, then prepare later dynamically optional arguments with presence tracking. `ishftc` prepares the first two arguments normally and the `SIZE` argument as optional. `associated` lowers the pointer argument as inquired and the target as optional.

Lowering for `min`/`max` computes an initial extremum from the first two operands. It then folds remaining operands one at a time. If an operand has a runtime presence check, an `if` expression either recomputes the extremum with that operand or carries the old value forward.

Lowering for `ishftc` supplies the third argument through an `if` expression. If `SIZE` is present, it uses the provided value converted to the result type. If absent, it uses the bit width of the result integer type, which is the intrinsic-specific default.

Lowering for `associated` constructs a target descriptor only when the optional target itself is present. If absent, it passes a `fir.absent` box. This distinction matters because disassociated pointers or unallocated allocatables are not treated as absent for `ASSOCIATED`.

## Dependencies

The file depends on Fortran evaluate APIs for `ProcedureRef`, expression unwrapping, folding/optional analysis, and whole-symbol extraction. It uses lowering callbacks and `StatementContext`, FIR builder utilities, intrinsic builder APIs, semantic optional checks, and MLIR/FIR control-flow/value operations.

Runtime memory cleanup is mediated through `StatementContext`; the custom lowerings themselves still call the central `fir::genIntrinsicCall` through the local wrapper.

## Integration Points

- Generic intrinsic lowering asks `intrinsicRequiresCustomOptionalHandling` before choosing this path.
- The prepare/lower split integrates with existing argument preparation so optional actuals can be evaluated safely and exactly where needed.
- `StatementContext` cleanup ensures temporary intrinsic results allocated by the intrinsic builder are freed after statement evaluation.
- `ASSOCIATED` integrates pointer/allocatable descriptor creation with FIR absent-box conventions.

## Risks

- `min`/`max` currently have a `TODO` for character results with dynamically optional arguments.
- The first two `min`/`max` operands are asserted non-optional in the custom path; changes in frontend argument validation or intrinsic rules must preserve this assumption.
- `lowerAssociated` intentionally uses `fir::IsPresentOp` on the target base rather than the generic optional callback; using the wrong presence test would confuse absent optionals with disassociated pointers or unallocated allocatables.
- `ishftc` assumes the result type is an integer type whose width is the absent `SIZE` default.
- Cleanup registration captures builder/location/address values; misuse of `StatementContext` lifetime could leak or free at the wrong point.

## Test and Build Signals

Useful tests should check FIR for `min`/`max` calls with optional third and later arguments, `ishftc` with absent optional `SIZE`, and `associated(pointer, optional_target)` where the target is absent, disassociated, and present. IR checks should verify conditional `fir.if` selection, absent descriptor creation for `ASSOCIATED`, and cleanup emission for intrinsics that return allocated temporaries.

Build signals include successful compilation against the FIR intrinsic builder callback interfaces and no assertion failures in intrinsic lowering tests for supported optional-argument cases.
