# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/CUFOpConversion.h

## Purpose
`CUFOpConversion.h` declares rewrite-pattern population entry points for converting CUDA Fortran operations and related FIR operations.

## Important APIs/data structures
APIs are `cuf::populateCUFToFIRConversionPatterns(const fir::LLVMTypeConverter &, mlir::DataLayout &, const mlir::SymbolTable &, mlir::RewritePatternSet &)` and `cuf::populateFIRCUFConversionPatterns(const mlir::SymbolTable &, mlir::RewritePatternSet &)`.

## Control flow
CUF conversion passes populate pattern sets, then MLIR rewrite/conversion infrastructure applies them to CUF and FIR operations. The first API lowers CUF operations to runtime calls or FIR-level forms; the second adjusts FIR operations in the presence of CUF constructs.

## Dependencies
It depends on MLIR pass infrastructure and forward declarations for FIR LLVM type conversion, MLIR data layout, and symbol tables.

## Integration points
The `cuf-convert` and `cuf-convert-late` passes declared in `Transforms/Passes.td` are natural consumers.

## Risks
CUF/FIR interactions are order-sensitive; applying late or early conversion patterns in the wrong phase can leave unsupported ops or lose CUDA-specific attributes. Symbol-table accuracy matters for runtime call generation.

## Test/build signals
IR tests should cover CUF operation lowering, FIR adjustments around CUF constructs, and late conversion behavior.
