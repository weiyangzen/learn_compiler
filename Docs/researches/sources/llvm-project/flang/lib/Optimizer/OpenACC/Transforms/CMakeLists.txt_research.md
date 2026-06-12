# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `FIROpenACCTransforms` Flang library. It collects OpenACC transformation pass implementation files and declares generated-pass dependencies plus FIR, HLFIR, OpenACC, MLIR IR, pass, and transform utility link dependencies.

## Important APIs and Data Structures
- `add_flang_library(FIROpenACCTransforms ...)` is the key build declaration.
- Source entries are `ACCDeclareActionConversion.cpp`, `ACCInitializeFIRAnalyses.cpp`, `ACCOptimizeFirstprivateMap.cpp`, `ACCRecipeBufferization.cpp`, and `ACCUseDeviceCanonicalizer.cpp`.
- `DEPENDS FIROpenACCPassesIncGen` ensures generated pass declarations are available.
- `LINK_LIBS` and `MLIR_LIBS` list static build-time dependencies.

## Control Flow
CMake evaluates the library declaration, registers the listed source files, adds the generated pass dependency, and links the declared FIR/HLFIR/OpenACC/MLIR components into the library target.

## Dependencies
The target depends on FIR analysis, builder, dialect, dialect support, OpenACC analysis/support, HLFIR dialect, MLIR IR/pass infrastructure, OpenACC dialect/utilities, and MLIR transform utilities.

## Integration Points
This library is the build container for the OpenACC transform passes researched in this group. Other Flang pipeline or driver targets can link `FIROpenACCTransforms` to access generated pass creation functions and pass implementations.

## Risks
Adding a transform source without updating this file will leave it out of the build. Missing link libraries may appear as unresolved symbols from FIR builders, OpenACC utilities, or MLIR pattern/pass APIs. Overbroad dependencies can increase build coupling, while missing generated-pass dependencies can break parallel builds.

## Test and Build Signals
The main signal is successful CMake configuration and compilation of `FIROpenACCTransforms`. Incremental build failures in this target usually identify missing source entries, missing include generation, or incomplete link dependencies for newly used MLIR/FIR APIs.
