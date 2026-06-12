# Research: sources/llvm-project/flang/unittests/Optimizer/CMakeLists.txt

## Purpose
This CMake file builds the `FlangOptimizerTests` GoogleTest executable for FIR/HLFIR optimizer and builder unit tests.

## Important APIs/Data Structures
- `get_property(... MLIR_DIALECT_LIBS)` and `MLIR_EXTENSION_LIBS` collect MLIR link dependencies.
- `LLVM_LINK_COMPONENTS` requests `TargetParser`.
- `LIBS` lists Flang dialect, builder, analysis, codegen dialect, support, HLFIR, and MIF libraries.
- `add_flang_unittest(FlangOptimizerTests ...)` declares the optimizer test executable and source list.
- `target_link_libraries()` and `mlir_target_link_libraries()` attach Flang and MLIR dependencies.

## Control Flow
CMake gathers MLIR libraries, defines core link libraries, registers all optimizer test sources, adds dialect dependencies when not in standalone builds, and links the resulting test target against Flang and MLIR libraries.

## Dependencies
The target depends on FIR, HLFIR, CUF, MIF, builder, analysis, support, and MLIR dialect/extension libraries. It also depends on generated dialect targets through the `DEPENDS` section.

## Integration Points
This is the build aggregation point for the optimizer unit tests in the listed source set, including runtime-call builders, FIR builder utilities, FIR types/context, variables, and call interfaces.

## Risks
Adding a test source without listing required libraries can produce link failures. Dialect dependency handling differs in standalone and in-tree builds, so dependency changes need care.

## Test/Build Signals
Successful build of `FlangOptimizerTests` means the optimizer tests compile and link against the current FIR/HLFIR/MLIR library graph. Passing the executable validates the covered optimizer helper contracts.
