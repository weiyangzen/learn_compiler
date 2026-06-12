# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/CUFGPUToLLVMConversion.h

## Purpose
`CUFGPUToLLVMConversion.h` declares pattern population for converting GPU operations lowered from CUDA Fortran into LLVM/runtime-oriented forms.

## Important APIs/data structures
The exported API is `cuf::populateCUFGPUToLLVMConversionPatterns(fir::LLVMTypeConverter &, mlir::RewritePatternSet &, mlir::PatternBenefit benefit = 1)`.

## Control flow
A conversion pass calls the function to add GPU-to-LLVM rewrite patterns with a chosen pattern benefit. MLIR's dialect conversion driver later applies those patterns.

## Dependencies
It depends on MLIR pass registry and dialect conversion infrastructure, plus FIR LLVM type conversion.

## Integration points
The `cuf-gpu-convert-to-llvm` pass in `Transforms/Passes.td` uses this kind of pattern population in the CUDA Fortran lowering path.

## Risks
Pattern legality and benefit ordering can affect which rewrites fire. The FIR LLVM type converter must be configured consistently with the surrounding codegen pipeline.

## Test/build signals
Tests should cover GPU operations emitted from CUF lowering and verify expected LLVM dialect/runtime call output.
