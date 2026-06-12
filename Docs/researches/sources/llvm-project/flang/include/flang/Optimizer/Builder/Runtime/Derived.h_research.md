# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Derived.h

## Purpose
`Runtime/Derived.h` declares builder helpers for derived-type runtime operations. It covers default initialization, clone initialization, destruction, finalization, destruction without finalization, nullification with dynamic type setup, and type relationship inquiries.

## Important APIs/Data Structures
The APIs are `genDerivedTypeInitialize`, `genDerivedTypeInitializeClone`, `genDerivedTypeDestroy`, `genDerivedTypeFinalize`, `genDerivedTypeDestroyWithoutFinalization`, `genNullifyDerivedType`, `genSameTypeAs`, and `genExtendsTypeOf`. They operate on descriptor boxes and, for nullification, a `fir::RecordType` and rank.

## Control Flow
Lowering emits these calls around object lifetime events: initialize newly allocated or declared derived entities, clone initialization from another box, finalize/destroy on exit or deallocation, and set boxed pointer descriptors to null with correct dynamic type. Type inquiry intrinsics return scalar MLIR values.

## Dependencies
The header forward declares MLIR value/location and FIR builder/record type. It depends on FIR descriptor representation and runtime derived-type metadata.

## Integration Points
This API integrates assignment, allocation/deallocation, finalization lowering, polymorphic handling, and intrinsics such as `SAME_TYPE_AS` and `EXTENDS_TYPE_OF`.

## Risks
Finalization and destruction ordering is semantically important. Calling destroy without required finalization, or finalizing twice, can break user-defined finalizers. Dynamic type and rank passed to nullification must match the descriptor.

## Test/Build Signals
Tests should cover derived type initialization/finalization, allocatable components, polymorphic objects, pointer nullification, clone initialization, and type inquiry intrinsics. Runtime tests are needed for finalizer side effects.
