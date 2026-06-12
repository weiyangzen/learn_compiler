# Research: sources/llvm-project/flang/lib/Optimizer/Analysis/CMakeLists.txt

## Purpose

This CMake file defines the `FIRAnalysis` Flang library. It groups FIR optimizer analysis sources and declares their dialect, support, and MLIR dependencies for the build.

## Important APIs/Data Structures

- `add_flang_library(FIRAnalysis ...)` is the central build declaration.
- Source files listed are `AliasAnalysis.cpp`, `ArraySectionAnalyzer.cpp`, and `TBAAForest.cpp`.
- `DEPENDS` names generated or separately built dialect/support targets needed before this library.
- `LINK_LIBS` and `MLIR_LIBS` define link-time dependencies.

## Control Flow

CMake evaluates this file by registering one Flang library target. It first adds the three analysis implementation files, then wires generated dialect dependencies, then links FIR/CUF/HLFIR support libraries and MLIR dialect libraries.

## Dependencies

The target depends on `CUFDialect`, `FIRDialect`, `FIRSupport`, and `HLFIRDialect`. It links CUF, FIR, FIR support, HLFIR, MLIR IR, OpenACC, OpenACC utilities, OpenMP, function, LLVM, and math transform dialect libraries.

## Integration Points

`FIRAnalysis` is linked by optimizer builder and transformation code that uses alias analysis, array-section analysis, and TBAA forest construction. The builder CMake target explicitly links `FIRAnalysis`, making these analyses available to FIR builder utilities as well as optimizer passes.

## Risks

Missing a source file here means new analysis code will not compile into the library. Missing generated dialect dependencies can create parallel build races. Missing link libraries usually surface as unresolved symbols when analyses reference additional MLIR or Flang dialect operations.

## Test/Build Signals

The primary signal is configuring and building the Flang optimizer libraries. Any new include or operation use in `AliasAnalysis.cpp`, `ArraySectionAnalyzer.cpp`, or `TBAAForest.cpp` should be checked against this dependency list. Lit tests that instantiate optimizer passes provide downstream validation that the library links and loads correctly.
