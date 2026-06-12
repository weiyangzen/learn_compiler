# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Support.h

## Purpose
`Runtime/Support.h` declares miscellaneous descriptor support runtime-call builders. It currently exposes descriptor copy/update and assumed-size inquiry support.

## Important APIs/Data Structures
`genCopyAndUpdateDescriptor` emits a call that copies one descriptor to another while changing dynamic type, attribute, and/or lower bounds. `genIsAssumedSize` emits a call that queries whether a boxed array descriptor represents an assumed-size entity.

## Control Flow
Lowering prepares source/destination descriptors plus optional metadata update values, then calls `genCopyAndUpdateDescriptor` to create a modified descriptor. Assumed-size checks pass a box to `genIsAssumedSize` and use the returned scalar boolean-like MLIR value in subsequent control flow or bounds handling.

## Dependencies
The header forward declares MLIR value/location and `fir::FirOpBuilder`. It relies on runtime descriptor support APIs and FIR box conventions.

## Integration Points
This API supports descriptor rewriting in pointer/allocatable/polymorphic paths and assumed-size array handling for inquiry or directive lowering code.

## Risks
Descriptor updates must preserve all fields not explicitly changed. Dynamic type, attributes, and lower bounds are high-impact metadata. Assumed-size detection must not be confused with zero-size or deferred-shape arrays.

## Test/Build Signals
Tests should cover descriptor copy/update for dynamic type and lower bounds and assumed-size inquiries in lowered FIR. Runtime tests can verify resulting descriptors behave correctly under array inquiry operations.
