# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/Support/CMakeLists.txt

## Purpose
This CMake file defines the `FIRDialectSupport` library containing shared FIR support code for kind mapping and module context attributes.

## Important APIs and Data Structures
- `get_property(dialect_libs GLOBAL PROPERTY MLIR_DIALECT_LIBS)` collects registered MLIR dialect libraries.
- `add_flang_library(FIRDialectSupport ...)` creates the target.
- Source files are `KindMapping.cpp` and `FIRContext.cpp`.
- Generated dependency: `intrinsics_gen`.
- MLIR dependencies and link libraries include `MLIRIR` and `${dialect_libs}`.

## Control Flow
CMake gathers MLIR dialect libraries, declares the support target, orders it after intrinsic generation, and links it against MLIR IR plus dialect libraries required by support code.

## Dependencies
The target depends on FIR support source files, generated intrinsic data, and MLIR dialect libraries. `FIRContext.cpp` also references LLVM dialect attributes, and `KindMapping.cpp` references LLVM IR type IDs and command-line options.

## Integration Points
Libraries that need target triples, target features, default kind values, or kind-to-LLVM mappings link against `FIRDialectSupport`. HLFIR transforms and MIF both depend on this support layer indirectly or directly.

## Risks
- If support source files add new concrete dialect dependencies, `${dialect_libs}` may mask missing explicit links.
- Missing `intrinsics_gen` ordering can break builds using generated intrinsic information.
- Broad MLIR dialect linking can increase build coupling.

## Test/Build Signals
Successful build of `FIRDialectSupport` is the primary signal. Unit or lit tests that set/read module attributes and parse kind mapping command-line strings validate the behavior supplied by this target.
