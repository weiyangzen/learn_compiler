# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/FIRCG/CMakeLists.txt

## Purpose
This CMake file defines the `FIRCodeGenDialect` library, which packages the FIRCG operation implementation used by pre-codegen rewrites and later LLVM lowering.

## Important APIs/Data Structures
The key build declaration is `add_flang_library(FIRCodeGenDialect CGOps.cpp ...)`. It declares `CGOpsIncGen` as a generated dependency and links against `FIRDialect`.

## Control Flow
CMake creates the FIRCG dialect target from `CGOps.cpp`, ensures generated op include files are available first, and links parser/printer components plus `MLIRIR`.

## Dependencies
Dependencies include generated `CGOps` TableGen output, `FIRDialect`, LLVM `AsmParser` and `AsmPrinter`, and MLIR IR support.

## Integration Points
The resulting library is needed by passes such as `PreCGRewrite.cpp` that construct FIRCG operations and by codegen lowering libraries that consume them.

## Risks
Adding new FIRCG source files or generated dependencies requires updating this file. Missing `CGOpsIncGen` dependency can cause generated include build races.

## Test/Build Signals
The direct signal is successful build and link of `FIRCodeGenDialect`. Parser/printer and pre-codegen rewrite tests indirectly validate that the target provides generated FIRCG operation classes.
