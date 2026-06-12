# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/FIROpPatterns.h

## Purpose

`FIROpPatterns.h` defines base classes and helper APIs for FIR-to-LLVM conversion patterns. It centralizes descriptor extraction, type conversion, allocation placement, address-space handling, and TBAA tagging utilities.

## Important APIs and Data Structures

`ConvertFIRToLLVMPattern` extends `mlir::ConvertToLLVMPattern` and exposes helpers such as `convertObjectType`, `integerCast`, `getBoxTypePair`, `getValueFromBox`, `getDimsFromBox`, `getBaseAddrFromBox`, `loadTypeDescAddress`, `genBoxAttributeCheck`, `computeBoxSize`, `genGEP`, and `genAllocaAndAddrCastWithType`. Template classes `FIROpConversion<SourceOp>` and `FIROpAndTypeConversion<FromOp>` adapt typed FIR ops to MLIR conversion callbacks.

## Control Flow

Derived conversion patterns inherit the base helper set and implement typed `matchAndRewrite`. The template wrapper casts the generic operation to the source op, builds an adaptor, and dispatches to the derived overload. One-to-N conversion is supported through a generic adaptor path.

## Dependencies

The header depends on Flang `TypeConverter.h`, MLIR LLVM conversion common patterns, LLVM dialect ops, MLIR data layout, and FIR pass options.

## Integration Points

It is used by FIR-to-LLVM conversion implementations and connects `LLVMTypeConverter`, descriptor layout constants, address-space layout information, OpenMP/OpenACC allocation placement needs, and TBAA attachment.

## Risks

Descriptor field offsets and address-space casts are ABI-sensitive. Alloca insertion must respect outlined OpenMP/OpenACC regions. Incorrect TBAA tags can miscompile memory accesses. One-to-N pattern dispatch must remain compatible with MLIR conversion infrastructure.

## Test/Build Signals

Build signals include successful template instantiation for conversion patterns. Test signals include FIR box field extraction, descriptor-size computation, address-space-specific alloca tests, OpenMP/OpenACC region lowering, and conversion-pattern coverage for both 1-to-1 and 1-to-N rewrites.
