# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Assign.cpp

## Purpose

This file emits calls to the Fortran runtime assignment APIs for descriptor-based assignment cases. It covers ordinary assignment, polymorphic assignment, explicit-length character assignment, temporary assignment, and copy-in/copy-out assignment.

## Important APIs/data structures

The exported helpers are `genAssign`, `genAssignPolymorphic`, `genAssignExplicitLengthCharacter`, `genAssignTemporary`, `genCopyInAssign`, and `genCopyOutAssign`. Each operates on destination and source descriptor values and uses `getRuntimeFunc<mkRTKey(...)>`, `createArguments`, and `fir::CallOp`.

## Control flow

All functions follow the same sequence: fetch the runtime function, get its function type, create source filename and line values for diagnostic arguments, adapt `destBox` and `sourceBox` to the runtime ABI, and emit a no-result call. The only variation is the runtime key selected.

## Dependencies

The file depends on `Runtime/Assign.h`, `FIRBuilder.h`, `RTBuilder.h`, and `flang/Runtime/assign.h`.

## Integration points

Assignment lowering calls these helpers for cases that require runtime descriptor semantics: polymorphism, allocatable/pointer copy behavior, character length handling, temporaries, and argument copy-in/copy-out.

## Risks

Because the implementations are nearly identical, the primary risk is selecting the wrong runtime key for a semantic assignment case. Runtime ABI drift in source location argument positions would affect all helpers. The helpers assume descriptors have already been synchronized and are valid at the call site.

## Test/build signals

Tests should exercise intrinsic assignment, polymorphic assignment, deferred/explicit length character assignment, temporary assignment during expression lowering, and copy-in/copy-out argument cases. Generated FIR should show calls to the expected runtime symbol with source location operands.
