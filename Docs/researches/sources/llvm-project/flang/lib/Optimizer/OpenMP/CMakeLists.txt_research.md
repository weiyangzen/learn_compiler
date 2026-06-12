# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/CMakeLists.txt

## Purpose
This CMake file defines the `FlangOpenMPTransforms` library and includes the OpenMP transform pass implementations for Flang. It also adds the OpenMP support subdirectory.

## Important APIs and Data Structures
- `get_property(dialect_libs GLOBAL PROPERTY MLIR_DIALECT_LIBS)` captures MLIR dialect libraries for dependency/link use.
- `add_flang_library(FlangOpenMPTransforms ...)` declares the transform library.
- Listed sources include automap, do-concurrent conversion, function filtering, generic loop conversion, map finalization, unreachable target deletion, workdistribute/workshare lowering, nontemporal lowering, SIMD-only, and related mapping passes.
- `add_subdirectory(Support)` includes additional OpenMP support build targets.

## Control Flow
CMake retrieves MLIR dialect libraries, registers the source files into `FlangOpenMPTransforms`, declares generated pass dependencies, specifies FIR/HLFIR/Fortran support link libraries, adds MLIR dependencies and libraries, and then descends into the `Support` directory.

## Dependencies
The target depends on generated FIR/HLFIR/OpenMP declarations, FIR analysis/builder/codegen/dialect/support libraries, Fortran support utilities, HLFIR dialect, MLIR func/OpenMP/transform/IR/pass libraries, and globally registered MLIR dialect libraries.

## Integration Points
This is the build target for the OpenMP transform files in this group. Pipeline code and tools link this library to access OpenMP transformation passes such as `DoConcurrentConversion`, `GenericLoopConversion`, `FunctionFiltering`, and `LowerWorkdistribute`.

## Risks
The source list must stay synchronized with implemented passes. Missing generated dependencies can break parallel builds, and missing MLIR/FIR link entries can produce link failures as passes adopt new APIs. The global `dialect_libs` inclusion broadens link coverage but can obscure minimal dependency needs.

## Test and Build Signals
Successful configuration and compilation of `FlangOpenMPTransforms` are the primary signals. Any new OpenMP transform should be added here with its required generated-pass and library dependencies, then validated through Flang OpenMP transform tests.
