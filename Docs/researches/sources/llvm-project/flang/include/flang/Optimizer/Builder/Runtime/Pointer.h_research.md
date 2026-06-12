# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Pointer.h

## Purpose
`Runtime/Pointer.h` declares a focused helper for generating runtime pointer association calls for scalar targets. It supports descriptor updates for Fortran pointer association.

## Important APIs/Data Structures
The sole API is `genPointerAssociateScalar(fir::FirOpBuilder &builder, mlir::Location loc, mlir::Value desc, mlir::Value target)`. `desc` is the pointer descriptor and `target` is the scalar target address.

## Control Flow
Pointer assignment lowering prepares a descriptor for the pointer and an address for the scalar target, then calls this helper to emit the runtime association. More general pointer association APIs are declared in `Runtime/Intrinsics.h`.

## Dependencies
The header includes `mlir/IR/Value.h` and forward declares MLIR location and `fir::FirOpBuilder`. It depends on FIR descriptor conventions.

## Integration Points
This helper integrates pointer assignment lowering and runtime descriptor mutation for scalar pointer targets. It complements `MutableBox.h` and pointer association/remapping helpers in `Runtime/Intrinsics.h`.

## Risks
The helper is scalar-specific; using it for array or remapped association would lose bounds/shape information. Descriptor and target types must match the pointer's declared target type and dynamic type expectations.

## Test/Build Signals
Tests should verify scalar pointer association emits the correct runtime call and descriptor arguments. Array pointer association tests should ensure other APIs are selected instead.
