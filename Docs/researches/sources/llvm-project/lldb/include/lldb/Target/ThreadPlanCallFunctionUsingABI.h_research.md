# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanCallFunctionUsingABI.h

## Purpose

`ThreadPlanCallFunctionUsingABI.h` defines a specialized function-call plan that executes a target function through direct ABI register/stack preparation rather than JIT-generated call code.

## Important APIs and Data Structures

- `ThreadPlanCallFunctionUsingABI` derives from `ThreadPlanCallFunction`.
- Its constructor accepts a function address, LLVM function prototype type, LLVM return type, an array of `ABI::CallArgument`, and expression options.
- It overrides `GetDescription` and protected `SetReturnValue`.
- It stores a reference to the LLVM return type used for ABI return-value extraction.

## Control Flow

The plan reuses the general call-function setup/takedown lifecycle but differs in call preparation: it relies on `ABI::PrepareTrivialCall`-style argument placement using richer ABI argument metadata. After the call completes, it overrides return extraction to use the LLVM return type associated with that ABI-level call.

## Dependencies

The header depends on `ABI.h`, `Thread.h`, `ThreadPlanCallFunction.h`, LLDB private declarations, LLVM `ArrayRef`, and LLVM IR derived types.

## Integration Points

This class is an implementation choice for expression or utility-function paths that can issue a trivial ABI call without materializing a full JIT call wrapper. It depends on the target's ABI plugin and still integrates with `ThreadPlanCallFunction` stop, takedown, and state-restoration machinery.

## Risks

The stored LLVM return type is a reference, so the type object must outlive the plan. ABI argument descriptions must match the target function prototype and platform calling convention. Because it bypasses JIT call setup, unsupported ABI cases can fail validation or produce incorrect register/stack state.

## Test/Build Signals

Build signals include ABI call paths compiling with LLVM IR type references. Runtime signals include trivial calls on supported ABIs placing arguments correctly, extracting return values with the expected LLVM type, falling back or failing cleanly on unsupported prototypes, and preserving base call-function cleanup behavior.
