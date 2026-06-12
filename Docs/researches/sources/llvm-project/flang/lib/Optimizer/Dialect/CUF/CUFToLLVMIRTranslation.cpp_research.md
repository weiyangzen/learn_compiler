# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/CUF/CUFToLLVMIRTranslation.cpp

## Purpose
This file implements LLVM IR translation hooks for selected CUF dialect operations. It lowers CUF module and kernel registration operations to calls into the CUDA Fortran runtime.

## Important APIs/Data Structures
Key functions are `registerModule`, `getOrCreateFunctionName`, `registerKernel`, and `cuf::registerCUFDialectTranslation`. The translation interface class is `CUFDialectLLVMIRTranslationInterface`, derived from `LLVMTranslationDialectInterface`.

## Control Flow
`convertOperation` dispatches on `cuf::RegisterModuleOp` and `cuf::RegisterKernelOp`. Module registration looks up a generated binary global named from the module symbol, calls `CUFRegisterModule`, and maps the MLIR result to the LLVM handle. Kernel registration looks up the module pointer, kernel function symbol, creates or reuses a global string for the kernel name, and calls `CUFRegisterFunction`.

## Dependencies
The file depends on CUF dialect headers, runtime entry-name macros, MLIR LLVM translation interfaces, LLVM IR builder/module APIs, and LLVM formatting utilities.

## Integration Points
`registerCUFDialectTranslation` inserts the CUF dialect and adds the translation interface to the dialect registry. LLVM IR export uses this interface when it encounters CUF registration operations after lowering.

## Risks
The translation assumes binary globals follow the `<module>_binary` naming convention and that kernel symbols are available in the module translation. Missing globals or functions are emitted as translation errors. Unsupported CUF operations intentionally produce an error.

## Test/Build Signals
Tests should export IR containing `cuf.register_module` and `cuf.register_kernel`, verifying runtime calls, handle mapping, global string creation, and diagnostics for missing binary or kernel symbols. Build signals include linkage against runtime entry-name macros and MLIR LLVM export APIs.
