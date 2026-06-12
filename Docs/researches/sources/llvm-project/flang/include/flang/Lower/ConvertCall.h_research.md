# Research: sources/llvm-project/flang/include/flang/Lower/ConvertCall.h

## Purpose
This header declares helpers for lowering `evaluate::ProcedureRef` calls to FIR/HLFIR, including call operation creation, function result handling, intrinsic module procedure checks, host association arguments, and user-defined assignment calls.

## Important APIs/Data Structures
`LoweredResult` is a variant of `fir::ExtendedValue` and `hlfir::EntityWithAttributes`. `genCallOpAndResult()` emits a call for an already-lowered call site using `CallerInterface`. Other APIs include `argumentHostAssocs`, `isIntrinsicModuleProcRef`, `convertCallToHLFIR`, and `convertUserDefinedAssignmentToHLFIR`.

## Control Flow
Call lowering first uses `CallerInterface` to determine the ABI and place lowered arguments. `genCallOpAndResult()` emits the call, handles explicit result allocation or saving, passes host links for internal procedures, and reports whether finalization cleanup was emitted. HLFIR call conversion returns a function result entity or null for subroutines.

## Dependencies
The header depends on `AbstractConverter`, `CallInterface`, HLFIR tools, optional, and tuple support. It relies on evaluate procedure references and MLIR function types.

## Integration Points
Expression and statement lowering use these functions for function references, subroutine calls, elemental calls, user-defined assignment, and intrinsic module procedure dispatch. Host association support ties into internal procedure lowering.

## Risks
Arguments must already be correctly lowered and placed according to `CallerInterface`. Result finalization, explicit result allocation, elemental HLFIR context, and host link insertion are easy to mishandle. Intrinsic module procedure detection must match semantic/intrinsic tables.

## Test/Build Signals
Tests should cover functions and subroutines, elemental calls, character and array results, finalization, host-associated internal calls, intrinsic module procedures, and user-defined assignment.
