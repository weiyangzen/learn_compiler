# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/MIFOpConversion.h

## Purpose
`MIFOpConversion.h` declares rewrite-pattern population for converting MIF operations to runtime calls.

## Important APIs/data structures
The exported API is `mif::populateMIFOpConversionPatterns(const fir::LLVMTypeConverter &, mlir::DataLayout &, mlir::RewritePatternSet &)`.

## Control flow
The MIF conversion pass populates a pattern set with this function, then MLIR rewrite/dialect conversion infrastructure applies those patterns to MIF operations.

## Dependencies
It depends on MLIR LLVM common pattern support, pass infrastructure, and FIR LLVM type conversion.

## Integration points
The `mif-convert` pass in `Transforms/Passes.td` is the primary pass-level integration point.

## Risks
Runtime-call lowering depends on correct LLVM type conversion and data layout. Missing patterns can leave MIF operations illegal late in codegen.

## Test/build signals
IR conversion tests should cover representative MIF operations and verify runtime call signatures and control-flow output.
