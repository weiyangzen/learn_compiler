# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/FortranVariableInterface.cpp

## Purpose
This file implements verification logic for FIR interfaces representing Fortran variable declarations and variable storage overlays. It enforces shape, type parameter, box/raw-address, and storage-buffer invariants shared by declare-like operations.

## Important APIs and Data Structures
- `fir::FortranVariableOpInterface::verifyDeclareLikeOpImpl(mlir::Value memref)` validates declare-like variable operands.
- `fir::detail::verifyFortranVariableStorageOpInterface(mlir::Operation *op)` validates storage overlay operands and offsets.
- Interface methods used by the verifier include `getExplicitTypeParams`, `isCharacter`, `getElementType`, `isArray`, `getShape`, `getRank`, `getStorage`, and `getStorageOffset`.
- FIR types used in checks include `BaseBoxType`, box addresses, `RecordType`, `ShapeType`, `ShapeShiftType`, `ShiftType`, `SequenceType`, and `IntegerType`.

## Control Flow
Declare-like verification first classifies the base memory type as a box value, box address, or raw address. It then validates explicit type parameters: characters accept at most one length and require one for non-box raw bases; derived types require all LEN parameters unless boxed and reject extra ones; numeric, logical, and assumed types reject explicit length parameters. Array checks then validate that raw address arrays have shape or shapeshift operands, box addresses do not have a shape operand, and shape rank agrees with base rank.

Storage verification handles the optional storage reference separately. If no storage exists, the offset must be zero. If storage exists, it must unwrap to a one-dimensional `fir.array`/`SequenceType` of statically known extent with `i8` elements, and the offset cannot exceed the storage size.

## Dependencies
The implementation depends on the generated `FortranVariableInterface.cpp.inc`, FIR type helpers, MLIR type casting, and standard integer types.

## Integration Points
`hlfir.declare` and other FIR/HLFIR declare-like operations call these interface verifiers to centralize Fortran variable invariants. The storage interface is relevant for equivalence, common storage, and memory overlays represented as byte arrays.

## Risks
- The storage verifier explicitly does not verify `offset + sizeof(variable)` because data layout is not available.
- Shape verification depends on accurate `getRank()` results from the interface implementation.
- Box values and box addresses follow different rules; accidentally passing one representation where the other is expected can hide or over-report shape operands.

## Test/Build Signals
Build signals are generated interface compilation and operations implementing these interfaces. Test cases should cover character length parameter rules, derived LEN parameter counts, raw-address array shape requirements, rank mismatch diagnostics, box-address shape rejection, valid and invalid byte storage arrays, dynamic storage extent rejection, and offset overflow rejection.
