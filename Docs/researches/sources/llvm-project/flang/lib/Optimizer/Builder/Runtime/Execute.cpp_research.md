# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Execute.cpp

## Purpose

This file emits the runtime call for Fortran `EXECUTE_COMMAND_LINE`. It packages the command, optional wait/status/message descriptors, and source location operands for the runtime implementation.

## Important APIs/data structures

The exported API is `fir::runtime::genExecuteCommandLine`. It accepts `command`, `wait`, `exitstat`, `cmdstat`, and `cmdmsg` values and emits a call to the `ExecuteCommandLine` runtime key. An inline `isAbsent` helper recognizes `fir::AbsentOp` values, though this source does not currently use it.

## Control flow

The function fetches the runtime callee, gets its function type, creates source filename and line operands, adapts all arguments through `createArguments`, and emits a `fir::CallOp`. It has no local branching; optional argument semantics are expected to be encoded in the values supplied by the caller.

## Dependencies

The file depends on `Runtime/Execute.h`, `FIRBuilder.h`, `RTBuilder.h`, and `flang/Runtime/execute.h`.

## Integration points

Intrinsic lowering calls this helper when lowering `EXECUTE_COMMAND_LINE`. It integrates with optional argument lowering and character descriptor lowering performed before this function is called.

## Risks

The helper relies on callers passing proper absent or present values for optional arguments. Source line placement is ABI-sensitive. The unused `isAbsent` should not be mistaken for active filtering logic in this file.

## Test/build signals

Tests should cover calls with only a command and with combinations of `WAIT`, `EXITSTAT`, `CMDSTAT`, and `CMDMSG`. Generated FIR should include the runtime call and source location operands with compatible argument types.
