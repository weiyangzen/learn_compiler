# Research: sources/llvm-project/flang/lib/Utils/CMakeLists.txt

## Purpose
Defines the `FortranUtils` library, currently centered on shared OpenMP MLIR/FIR utility code.

## Important APIs/Data Structures
Important target is `FortranUtils`; source membership includes `OpenMP.cpp`. Declared dependencies include FIR dialect/builder and HLFIR dialect generation targets.

## Control Flow
CMake creates the library, lists generated dialect dependencies, links FIR/HLFIR/evaluate/support libraries, and links MLIR support, OpenMP, transform, and arithmetic dialect libraries.

## Dependencies
Depends on Flang optimizer dialect libraries, FIRBuilder, FortranEvaluate, FortranSupport, HLFIRDialect, and MLIR OpenMP/transform utilities.

## Integration Points
Integrated by OpenMP lowering/optimization code that needs common mapping and region-cloning helpers without duplicating them in dialect-specific libraries.

## Risks
Risks are link-order or dependency omissions when `OpenMP.cpp` starts using additional dialects. Utility libraries are often pulled into tools, so dependency bloat can affect build layering.

## Test/Build Signals
Build signal is `FortranUtils` compiling and all consumers resolving FIR/MLIR symbols. OpenMP lowering tests provide behavioral signal.
