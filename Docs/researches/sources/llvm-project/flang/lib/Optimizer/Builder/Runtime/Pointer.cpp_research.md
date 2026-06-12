# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Pointer.cpp

## Purpose

`Pointer.cpp` emits FIR calls to pointer-related Fortran runtime APIs. In this file the implemented surface is the scalar pointer association helper.

## Important APIs and Data Structures

- `fir::runtime::genPointerAssociateScalar` takes a `FirOpBuilder`, location, descriptor value, and scalar target value.
- It looks up the `PointerAssociateScalar` runtime function, obtains its `mlir::FunctionType`, adapts arguments with `fir::runtime::createArguments`, and emits a `fir::CallOp`.
- Key values are the pointer descriptor (`desc`) and target address/value (`target`) represented as `mlir::Value`.

## Control Flow

The function is a straight wrapper. It resolves the runtime declaration with `getRuntimeFunc<mkRTKey(PointerAssociateScalar)>`, materializes the two runtime arguments in signature order, and creates a call with no returned value.

## Dependencies

The file depends on `Pointer.h`, `FIRBuilder.h`, `RTBuilder.h`, and runtime declarations from `flang/Runtime/pointer.h`.

## Integration Points

Lowering paths for Fortran pointer assignment or association can use this helper when a scalar pointer descriptor needs to be associated with a target. It integrates FIR descriptor construction with the runtime pointer implementation.

## Risks

Because the helper performs no validation itself, callers must provide a descriptor and compatible scalar target. Runtime signature changes would need matching updates in the generated arguments. Array pointer association is not covered by this file.

## Test and Build Signals

Build signals include resolution of `PointerAssociateScalar` through `RTBuilder`. Test signals include FIR lowering checks for scalar pointer association and execution tests where pointer association status, target value access, and descriptor metadata remain correct after the runtime call.
