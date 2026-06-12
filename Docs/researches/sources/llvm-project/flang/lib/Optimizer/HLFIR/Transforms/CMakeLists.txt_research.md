# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `HLFIRTransforms` library containing HLFIR transformation and lowering passes.

## Important APIs and Data Structures
- `add_flang_library(HLFIRTransforms ...)` creates the transform target.
- Source files include `BufferizeHLFIR.cpp`, `ConvertToFIR.cpp`, `ExpressionSimplification.cpp`, `InlineElementals.cpp`, `InlineHLFIRAssign.cpp`, `InlineHLFIRCopyIn.cpp`, `LowerHLFIRIntrinsics.cpp`, `LowerHLFIROrderedAssignments.cpp`, `ScheduleOrderedAssignments.cpp`, `SimplifyHLFIRIntrinsics.cpp`, `OptimizedBufferization.cpp`, and `PropagateFortranVariableAttributes.cpp`.
- Generated dependencies include `CUFAttrsIncGen`, `FIRDialect`, and `HLFIROpsIncGen`.
- Link libraries include CUF, FIR analysis/dialect/builder/support/transforms, Flang OpenMP transforms, Fortran evaluate/support, and `HLFIRDialect`.
- LLVM components include `AsmParser`, `AsmPrinter`, and `Remarks`.

## Control Flow
CMake gathers global MLIR dialect libraries, declares all HLFIR transform sources in one library, ensures generated dialect/attribute files exist first, and links the pass implementation against FIR, HLFIR, OpenMP, and Fortran semantic support.

## Dependencies
The transform target depends on the HLFIR dialect, FIR builders and transformations, FIR support/context, CUF attributes, OpenMP transformations, Fortran semantic/evaluate support, MLIR IR, and global MLIR dialect libraries.

## Integration Points
Compiler pipelines link `HLFIRTransforms` to run bufferization, simplification, intrinsic lowering, ordered assignment scheduling/lowering, and conversion from HLFIR to FIR. `BufferizeHLFIR.cpp` is one member of this larger transform target.

## Risks
- Because many passes share one target, new dependencies introduced by any pass require this file to stay synchronized.
- Broad `${dialect_libs}` linkage may hide missing direct MLIR dependencies.
- Generated operation dependencies must match the TableGen files used by all transform sources.

## Test/Build Signals
Successful compilation of all listed passes is the main build signal. End-to-end HLFIR transform pipeline tests, individual pass lit tests, and link tests for tools that register HLFIR passes validate the target.
