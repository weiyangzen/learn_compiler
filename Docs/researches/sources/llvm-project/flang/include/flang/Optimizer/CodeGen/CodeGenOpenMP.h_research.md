# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/CodeGenOpenMP.h

## Purpose

`CodeGenOpenMP.h` declares specialized conversion-pattern population for OpenMP operations that contain FIR types or FIR-specific operand forms during FIR-to-LLVM lowering.

## Important APIs and Data Structures

The primary API is `populateOpenMPFIRToLLVMConversionPatterns(const LLVMTypeConverter &, mlir::RewritePatternSet &)`. It uses the FIR `LLVMTypeConverter` and MLIR rewrite pattern sets.

## Control Flow

There is no implementation flow in the header. CodeGen pass setup calls the population function after creating a type converter and pattern set; the implementation adds OpenMP-specific conversions.

## Dependencies

It depends on MLIR pass and pass registry headers and forward declares `fir::LLVMTypeConverter`.

## Integration Points

This file integrates the FIR-to-LLVM pass with OpenMP dialect lowering when default OpenMP conversion cannot handle intermingled FIR types and operations.

## Risks

If these patterns are not registered when needed, OpenMP regions may retain illegal FIR types after conversion. Pattern behavior must remain compatible with the shared `LLVMTypeConverter`.

## Test/Build Signals

Build signals include successful compilation of users and implementation linkage. Test signals include OpenMP FIR-to-LLVM conversion tests with FIR boxes, references, and region captures that default OpenMP lowering cannot convert alone.
