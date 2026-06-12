# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Assign.h

## Purpose
`Runtime/Assign.h` declares builder functions that emit Fortran runtime assignment calls for descriptor-backed entities. It handles normal assignment, polymorphic assignment, explicit-length character assignment, temporary assignment, and copy-in/copy-out assignment support.

## Important APIs/Data Structures
The APIs are `genAssign`, `genAssignPolymorphic`, `genAssignExplicitLengthCharacter`, `genAssignTemporary`, `genCopyInAssign`, and `genCopyOutAssign`. All operate on MLIR descriptor values, typically `fir.ref<fir.box<T>>` destinations and `fir.box<T>` sources.

## Control Flow
Lowering prepares destination and source descriptors and selects the assignment helper that matches semantic requirements. Allocatable destinations may have descriptors modified by runtime assignment rules. Copy-in/copy-out helpers operate on temporary and variable box addresses around calls or argument passing.

## Dependencies
The header forward declares MLIR value/location and `fir::FirOpBuilder`. It relies on the Fortran runtime assignment API and FIR descriptor conventions.

## Integration Points
This file connects intrinsic/defined assignment lowering, allocatable assignment semantics, polymorphic entities, temporary argument handling, and character assignment paths to runtime support.

## Risks
Using the wrong assignment helper can change allocation behavior, dynamic type, or character length semantics. Destination descriptors must be mutable where the runtime expects `fir.ref<fir.box<T>>`; passing a value descriptor instead of an address would be a serious ABI error.

## Test/Build Signals
Tests should cover allocatable assignment reallocation, polymorphic assignment, explicit vs deferred length character assignment, temporary copy-in/copy-out, and descriptor mutation. Failures often appear as incorrect runtime call names or wrong descriptor address/value passing.
