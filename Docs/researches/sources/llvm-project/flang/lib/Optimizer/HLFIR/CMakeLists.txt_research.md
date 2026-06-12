# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/CMakeLists.txt

## Purpose
This CMake file organizes the HLFIR optimizer subtree by adding its IR and transform subdirectories.

## Important APIs and Data Structures
- `add_subdirectory(IR)` enables the HLFIR dialect library build.
- `add_subdirectory(Transforms)` enables HLFIR transform pass library builds.

## Control Flow
During CMake configuration, the build descends first into `IR` and then into `Transforms`, making both HLFIR dialect definitions and transform passes available to higher-level Flang targets.

## Dependencies
This file has no direct source dependencies. It delegates dependency specification to the nested CMake files.

## Integration Points
The HLFIR subtree becomes part of the Flang optimizer build only through these subdirectory entries. Removing either entry would disconnect the dialect or transforms from normal builds.

## Risks
- The file assumes both nested directories exist and contain valid CMake configuration.
- Ordering matters if transforms depend on the dialect target defined under `IR`; the current order supports that dependency.

## Test/Build Signals
Successful CMake configuration and build of both `HLFIRDialect` and `HLFIRTransforms` confirm this file is functioning. Any HLFIR parser or transform test depends on this top-level inclusion.
