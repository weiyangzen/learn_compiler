# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Allocatable.cpp

## Purpose

This file emits FIR calls to Fortran runtime allocatable APIs. It covers `MOVE_ALLOC`, mold application, dimension bound setup, and descriptor-driven allocation.

## Important APIs/data structures

The public entry points are `genMoveAlloc`, `genAllocatableApplyMold`, `genAllocatableSetBounds`, and `genAllocatableAllocate`. They use `fir::runtime::getRuntimeFunc<mkRTKey(...)>`, `mlir::FunctionType`, `fir::runtime::createArguments`, and `fir::CallOp`.

`genMoveAlloc` may create a `fir::TypeDescOp` for declared polymorphic source type information. `genAllocatableAllocate` creates null/default operands for async object, absent error message boxes, missing `STAT`, and device initialization.

## Control flow

Each helper fetches the runtime callee, reads its function type, prepares ABI-conforming operands, and emits a call. Source filename and line operands are attached for runtime diagnostics where expected. `genMoveAlloc` branches on polymorphic source type to pass either a type descriptor or null descriptor. `genAllocatableAllocate` normalizes optional `hasStat` and `errMsg` arguments before calling the runtime.

## Dependencies

The file depends on `Runtime/Allocatable.h`, `FIRBuilder.h`, `RTBuilder.h`, and `flang/Runtime/allocatable.h`. It uses runtime keys from `Fortran::runtime`.

## Integration points

Allocation statement lowering and allocatable intrinsic lowering use these helpers when descriptor operations must be delegated to the runtime. They integrate with mutable-box descriptor construction and with runtime diagnostics through source location operands.

## Risks

Incorrect argument ordering or source-line index selection would break the runtime ABI. Polymorphic `MOVE_ALLOC` depends on correctly distinguishing unlimited polymorphic sources from declared polymorphic sources. `genAllocatableAllocate` currently hard-codes async object null and device initialization false, so CUDA/device allocation paths need separate handling if semantics change.

## Test/build signals

Tests should cover `MOVE_ALLOC` with intrinsic, polymorphic, and unlimited polymorphic allocatables; allocation with and without `STAT` and `ERRMSG`; allocation with mold; and bound setup across ranks. Build validation should catch runtime signature drift through C++ compilation and MLIR call type verification.
