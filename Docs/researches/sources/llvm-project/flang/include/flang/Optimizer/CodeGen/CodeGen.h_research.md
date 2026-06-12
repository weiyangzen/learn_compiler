# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/CodeGen.h

## Purpose

`CodeGen.h` is the public C++ interface for Flang CodeGen passes and FIR-to-LLVM conversion pattern population.

## Important APIs and Data Structures

It defines `FIRToLLVMPassOptions`, pass factory functions `createFIRToLLVMPass`, `createLLVMDialectToLLVMPass`, `populateFIRToLLVMConversionPatterns`, and `populatePreCGRewritePatterns`. Options include missing type descriptor handling, TBAA controls, type descriptor assembly renaming, and complex division range behavior.

## Control Flow

Clients construct pass options, create passes, add them to an MLIR pipeline, and optionally populate conversion or pre-CodeGen rewrite patterns. The header also includes generated declarations and registration macros from `CGPasses.h.inc`.

## Dependencies

Dependencies include Flang frontend codegen options, MLIR builtin ops and pass infrastructure, LLVM modules and streams, and generated pass declarations.

## Integration Points

This header is used by driver pipeline construction, CodeGen implementation files, and test tools that register Flang CodeGen passes. It connects FIR/HLFIR lowering to MLIR LLVM dialect and eventually LLVM IR printing.

## Risks

Options such as missing descriptor handling are debugging aids and may produce runtime-crashing IR if misused. TBAA and type descriptor renaming must align with earlier passes. Complex division options must match frontend expectations.

## Test/Build Signals

Build signals include generated pass include availability and successful linkage of declared factories. Test signals include pass registration, FIR-to-LLVM conversion tests with and without TBAA, descriptor-related tests, and LLVM IR emission tests using the printer callback.
