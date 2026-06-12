# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/CUDA/CUFAllocationConversion.h

## Purpose
`CUFAllocationConversion.h` declares conversion-pattern population for CUDA Fortran allocation-related operations.

## Important APIs/data structures
The main API is `cuf::populateCUFAllocationConversionPatterns(const fir::LLVMTypeConverter &, mlir::DataLayout &, const mlir::SymbolTable &, mlir::RewritePatternSet &)`.

## Control flow
Pass implementations call this function to add rewrite patterns into a pattern set. Those patterns convert CUF allocation operations into runtime calls using the provided type converter, data layout, and symbol table.

## Dependencies
The header depends on MLIR pass infrastructure and forward declarations for FIR LLVM type conversion, MLIR data layout, and symbol tables.

## Integration points
The `cuf-allocation-convert` pass in `Transforms/Passes.td` is the likely consumer. It fits into the CUDA Fortran lowering path before or during conversion toward LLVM/runtime calls.

## Risks
Allocation lowering is layout- and symbol-sensitive. Pattern population must use a data layout consistent with the module and must resolve runtime symbols correctly.

## Test/build signals
Build coverage comes from CUDA transform implementations. IR tests should check CUF allocation ops lower to expected runtime calls with correct descriptor, size, and symbol handling.
