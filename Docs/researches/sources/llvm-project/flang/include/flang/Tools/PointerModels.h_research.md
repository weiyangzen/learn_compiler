# Research: sources/llvm-project/flang/include/flang/Tools/PointerModels.h

## Purpose
Defines a reusable external MLIR OpenMP pointer-like type model for FIR pointer-like types that expose `getElementType`.

## Important APIs/Data Structures
`OpenMPPointerLikeModel<T>` derives from `mlir::omp::PointerLikeType::ExternalModel` and implements `getElementType(mlir::Type pointer)` by casting to `T` and calling `T::getElementType()`.

## Control Flow
The model performs a type cast and delegates element-type extraction to the concrete type.

## Dependencies
Depends on `mlir/Dialect/OpenMP/OpenMPDialect.h` for the interface and external model base.

## Integration Points
Used when registering FIR types with the MLIR OpenMP dialect's `PointerLikeType` interface, allowing OpenMP lowering/passes to treat FIR pointer-like types uniformly.

## Risks
The template assumes `T` is a valid MLIR type and has `getElementType`. Registering it for an incompatible type will fail to compile or assert at runtime on bad casts.

## Test/Build Signals
Build coverage comes from dialect/interface registration code. MLIR/OpenMP lowering tests should verify FIR pointer-like types are accepted where OpenMP pointer-like values are required.
