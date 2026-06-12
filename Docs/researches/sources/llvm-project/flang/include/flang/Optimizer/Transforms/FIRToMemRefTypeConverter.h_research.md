# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/FIRToMemRefTypeConverter.h

## Purpose
`FIRToMemRefTypeConverter.h` defines `fir::FIRToMemRefTypeConverter`, a type converter used by FIR-to-MemRef conversion to map supported FIR memory/entity types to MLIR MemRef types.

## Important APIs/data structures
The class derives from `mlir::TypeConverter` and stores a `KindMapping`, `convertComplexTypes`, and `convertScalarTypesOnly`. APIs include `setConvertComplexTypes`, `setConvertScalarTypesOnly`, `convertibleMemrefType`, `isEmptyArray`, `convertibleType`, and `convertMemrefType`. The constructor installs identity conversion, `fir::LogicalType` conversion to integers, and source/target materializations using `fir::ConvertOp`.

## Control flow
The converter recursively unwraps FIR reference, pointer, heap, sequence, and box types to decide convertibility. `convertMemrefType` maps character types to integer-element memrefs with length dimensions, reverses FIR sequence shape order for MemRef, and turns boxes into dynamic-strided memrefs.

## Dependencies
It depends on FIR dialect/ops/types, FIR context kind mapping, MLIR builtin types/attributes, and dialect conversion support.

## Integration points
The `fir-to-memref` transform pass uses this converter to lower FIR memory operations to MemRef-compatible IR.

## Risks
Shape reversal, character length handling, and boxed dynamic-strided layout are correctness-critical. Unsupported FIR types intentionally remain non-convertible; broadening conversion without corresponding op rewrites can produce invalid MemRef IR.

## Test/build signals
Tests should cover logical conversion, character scalar and variable-length conversion, arrays with shape reversal, empty arrays, boxed arrays with dynamic strides, complex conversion toggling, and materialization via `fir.convert`.
