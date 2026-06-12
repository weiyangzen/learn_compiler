# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/CUF/CMakeLists.txt

## Purpose
This CMake file defines the `CUFDialect` library for CUDA Fortran operations and LLVM IR translation support. It also includes the `Attributes` subdirectory before building the dialect.

## Important APIs/Data Structures
The main build declaration is `add_flang_library(CUFDialect CUFDialect.cpp CUFOps.cpp CUFToLLVMIRTranslation.cpp ...)`. It links `CUFAttrs`, `FIRDialect`, and `FIRDialectSupport`.

## Control Flow
CMake first processes `Attributes`, then builds `CUFDialect` from dialect initialization, operation implementation, and LLVM IR translation sources. It declares generated dependencies for CUF attributes and ops.

## Dependencies
Dependencies include `CUFAttrsIncGen`, `CUFOpsIncGen`, parser/printer/remarks LLVM components, `MLIRIR`, `MLIRGPUDialect`, and `MLIRTargetLLVMIRExport`.

## Integration Points
The library exposes CUF operations to optimizer pipelines and provides translation hooks for CUF registration operations during LLVM IR export. It depends on FIR because CUF operations use FIR types and attributes.

## Risks
New CUF operation files or translation features must be added here or they will not link. Generated include dependency drift can cause build races. Coupling to FIR means changes in FIR support libraries can require link updates.

## Test/Build Signals
Successful build of `CUFDialect` validates CUF op generation, FIR linkage, and LLVM IR translation linkage. Dialect parser/printer, verifier, and LLVM export tests should cover the sources included here.
