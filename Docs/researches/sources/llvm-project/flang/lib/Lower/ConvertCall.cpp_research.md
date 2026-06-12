# Research: sources/llvm-project/flang/lib/Lower/ConvertCall.cpp

## Purpose

`ConvertCall.cpp` lowers Fortran procedure references into HLFIR/FIR call IR. It covers user procedures, statement functions, intrinsic procedures, intrinsic module procedures with lowering handlers, elemental calls with array operands, dynamic dispatch, procedure pointer calls, CUDA kernel launch syntax, optional argument presence, sequence association descriptor remapping, result storage, and call-related cleanup.

The file is the call-lowering bridge between evaluated Fortran `ProcedureRef`/`ActualArgument` data and emitted MLIR operations such as `fir.call`, `fir.dispatch`, `cuf.kernel_launch`, `hlfir.elemental`, `hlfir.associate`, `hlfir.copy_in`, `hlfir.copy_out`, `hlfir.as_expr`, `hlfir.destroy`, and `fir.save_result`.

## Important APIs and Data Structures

- `Fortran::lower::convertCallToHLFIR(...)`: public entry point for procedure references. It builds a `CallContext`, handles special exactly-once execution for non-elemental function calls inside masked `where` expressions, and delegates to `genProcedureRef`.
- `Fortran::lower::convertUserDefinedAssignmentToHLFIR(...)`: lowers defined assignment calls using pre-lowered left and right entities, with copy-in disabled because region assignment handles it.
- `Fortran::lower::genCallOpAndResult(...)`: emits the actual call operation and packages the result. It handles caller-allocated results, indirect calls, host association arguments, implicit-interface casts, `ignore_tkr(c)` descriptor type adjustment, CUDA chevrons, dynamic dispatch, normal `fir.call`, `fir.save_result`, result finalization/destruction, allocatable result cleanup, and BIND(C) character results.
- `Fortran::lower::PreparedActualArgument::getActual(...)`: retrieves either a stored HLFIR entity or an element from an elemental address/value under current elemental indices.
- `Fortran::lower::argumentHostAssocs(...)`: returns the host-association tuple when a function address refers to an internal procedure needing the hidden host association argument.
- `CallContext`: local aggregate carrying `ProcedureRef`, converter, symbol map, statement context, result type, location, and copy-in policy through call lowering helpers. It also answers whether a call is elemental with array operands, a statement function, or BIND(C).
- `CallCleanUp`: local cleanup variant for copy-in/copy-out (`hlfir.copy_out`) and expression associations (`hlfir.end_associate`).
- `PreparedDummyArgument`: local holder for a prepared call operand plus cleanup actions.
- `ConditionallyPreparedDummy`: builds the result threading needed when optional actual argument preparation must be guarded by a runtime `fir.if`.
- `ElementalCallBuilder<ElementalCallBuilderImpl>`: CRTP template for common elemental loop/`hlfir.elemental` construction.
- `ElementalUserCallBuilder`: elemental user-procedure specialization.
- `ElementalIntrinsicCallBuilder`: elemental intrinsic specialization.

## Control Flow

`convertCallToHLFIR` is the outer entry. For non-elemental function calls inside masked HLFIR `where` regions, it creates `hlfir.exactly_once`, lowers the call in a local statement context, yields the result, then adapts the result back into an HLFIR entity. Otherwise, it constructs `CallContext` and calls `genProcedureRef`.

`genProcedureRef` selects the call family. Specific intrinsic procedure references go to `genIntrinsicRef`. Intrinsic module procedure references can also be intercepted if an intrinsic handler exists and the procedure is not BIND(C). Statement functions go to `genStmtFunctionRef`. Remaining calls create a `CallerInterface`, generate a call-site function type, lower each actual argument to `PreparedActualArgument`, and then either use `ElementalUserCallBuilder` for elemental array calls or `genUserCall` for scalar/non-elemental user calls.

User-call lowering first prepares actuals via `prepareUserCallArguments`. This maps each `CallerInterface::PassedEntity` according to pass mode: direct value, base address, box, boxchar, mutable box for pointer/allocatable, procedure box reference, character procedure tuple, or absent optional. `preparePresentUserCallActualArgument` performs the main storage and packaging work: dereference pointer/allocatable actuals when appropriate, adjust dynamic type for polymorphic-to-nonpolymorphic passing, decide copy-in/copy-out with `ActualArgNeedsCopy`, create VALUE or parameter temporaries, rebox descriptors, enforce BIND(C) zero lower bounds, preserve or ignore TKR properties, and cast volatility. Optional actuals with runtime presence are wrapped by `prepareUserCallActualArgument` in a generated `fir.if` so unsafe address/descriptor reads happen only when present.

After argument preparation, `genUserCall` calls `genCallOpAndResult`. That function allocates caller-side result storage if required, maps result specification symbols, handles indirect procedure designators, repairs mismatched implicit-interface signatures by casting to function pointers when needed, appends hidden host associations, builds operands, and selects among `cuf::KernelLaunchOp`, `fir::DispatchOp`, and `fir::CallOp`. It then saves results if needed, packages returned values into `LoweredResult`, and attaches cleanup for derived/allocatable/finalizable function results.

Intrinsic-call lowering builds prepared operands in `genIntrinsicRef`, with special handling for absent optional arguments, `TYPE(*)`, bitwise comparison overflow flags, and intrinsic argument lowering rules. It then chooses custom optional handling, HLFIR intrinsic ops, or the regular intrinsic call library path. `genCustomIntrinsicRefCore` supports custom optional lowering callbacks, while `genIntrinsicRefCore` converts prepared actuals to values, addresses, boxes, or inquired extended values and calls `genIntrinsicCall`. `genHLFIRIntrinsicRefCore` first tries `lowerHlfirIntrinsic` when enabled by `-use-hlfir-intrinsic-ops`, then falls back to `genIntrinsicRefCore`.

Elemental calls are routed through `ElementalCallBuilder`. It dereferences pointer/allocatable actuals, computes the elemental shape, enforces ordered execution for impure calls or modified arguments, associates array expressions when order matters, and emits either a loop nest for elemental subroutines or an `hlfir.elemental` expression for elemental functions. Result length parameters for character elemental functions are computed before the loop, using mock dummy arguments for user calls when result specification expressions depend on dummy symbols.

## Dependencies

This file depends heavily on Flang lowering and optimizer layers:

- Lowering interfaces: `AbstractConverter`, `CallerInterface`, `PreparedActualArgument`, `StatementContext`, `SymMap`, PFT utilities, expression-to-HLFIR conversion, variable/procedure designator conversion, custom intrinsic lowering, and HLFIR intrinsic lowering.
- FIR/HLFIR builder helpers: `FirOpBuilder`, box/mutable box helpers, character helpers, intrinsic call builder, low-level intrinsics, CUDA descriptor runtime checks, derived-type runtime cleanup, and TODO/fatal diagnostics.
- MLIR/FIR/HLFIR operations: `fir.call`, `fir.dispatch`, `fir.embox`, `fir.rebox`, `fir.rebox_assumed_rank`, `fir.save_result`, `fir.absent`, `fir.if`, `hlfir.declare`, `hlfir.designate`, `hlfir.associate`, `hlfir.copy_in`, `hlfir.copy_out`, `hlfir.elemental`, `hlfir.exactly_once`, `hlfir.destroy`, and `cuf.kernel_launch`.
- Fortran semantic/evaluate helpers: procedure characteristics, optional-argument rules, actual-copy analysis, symbol attributes, type information, statement functions, derived-type finalization checks, and intrinsic metadata.
- LLVM support utilities: `TypeSwitch`, `CommandLine`, `Debug`, `zip`, `SmallVector`, and option parsing.

## Integration Points

- `CallerInterface` is the central contract for user procedure ABI decisions: pass mode, dummy/result types, passed result, hidden host associations, dispatch requirements, CUDA chevrons, procedure attributes, and symbol mapping.
- HLFIR expression lowering feeds this file through `convertExprToHLFIR`, `convertVectorSubscriptedExprToElementalAddr`, and translation helpers that convert HLFIR entities into FIR extended values, addresses, boxes, or values.
- Intrinsic lowering integrates through `fir::lookupIntrinsicHandler`, `genIntrinsicCall`, `lowerHlfirIntrinsic`, `lowerCustomIntrinsic`, and custom optional argument preparation.
- Statement cleanup is coordinated through `StatementContext`; immediate copy-out cleanup and deferred `hlfir.end_associate`/`hlfir.destroy` cleanup are carefully ordered around calls.
- Runtime integration appears in derived-type destruction/finalization, CUDA descriptor section checks, CUDA kernel launch lowering, and allocatable deallocation.
- Symbol mapping integrates result and dummy specification expressions through `mapCallInterfaceSymbolsForResult`, `mapCallInterfaceSymbolsForDummyArgument`, and local `SymMap` scopes.

## Risks

- Optional argument handling is easy to regress because descriptor, address, and character-length reads can be invalid when an actual is absent. The guarded `fir.if` paths are essential for dynamic optional actuals.
- Sequence association remapping intentionally happens after all actuals are lowered and copy-in/copy-out has been generated. Reordering this can use dummy shape where actual shape is required or can read absent descriptors.
- Implicit-interface mismatch support relies on function pointer casts and selective operand conversion. Changes can affect legacy Fortran behavior, ABI compatibility, and diagnostics.
- Result cleanup is subtle for allocatable, pointer, derived, polymorphic, elemental, and HLFIR expression results. Incorrect finalization or `mustFree` flags can leak, double free, or destroy values too early.
- Elemental calls have ordering requirements for impure procedures and modified arguments. Hoisting loads or associations across the loop can violate Fortran evaluation order.
- Character procedure tuples, BIND(C) character returns, C_PTR/C_FUNPTR VALUE arguments, ignore-TKR cases, and assumed-rank reboxing all encode ABI edge cases with narrow expected types.
- Several paths intentionally emit `TODO` or fatal errors for unsupported cases such as length-parameterized derived type sequence association, elemental PDT result length parameters, polymorphic elemental function results, and derived VALUE arguments in older lowering assumptions.

## Test and Build Signals

- Good coverage should include user function/subroutine calls, statement functions, intrinsic calls, intrinsic module procedures, dynamic dispatch, indirect calls, procedure dummy/procedure pointer arguments, and defined assignment.
- Optional argument tests should cover absent statically optional arguments, dynamically optional forwarded arguments, optional allocatable/pointer actuals passed to non-pointer/non-allocatable dummies, optional character descriptors, and optional elemental intrinsic arguments.
- ABI-focused tests should check BIND(C), C_PTR/C_FUNPTR by VALUE, character returns, character procedure dummy mismatches, host-associated internal procedures, ignore_tkr(c/t/r) descriptors, assumed-rank dummies, sequence association, and implicit-interface mismatch casts.
- Elemental tests should verify array shape selection, scalar hoisting, vector-subscripted actuals, ordered impure calls, intent(out)/intent(inout) elemental calls, dynamic character result lengths, and cleanup of elemental function results.
- Result lifetime tests should check derived-type finalization, allocatable function results, pointer results, polymorphic restrictions, caller-allocated array/character results, and `fir.save_result`.
- Build signals are MLIR/FIR operation verification, Flang lowering tests that match emitted `fir.call`/`fir.dispatch`/`hlfir.elemental`/`hlfir.destroy` patterns, and runtime tests that expose copy-in/copy-out, finalization, and optional-presence behavior.
