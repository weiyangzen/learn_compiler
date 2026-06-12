# Research: sources/llvm-project/flang/examples/CMakeLists.txt

## Purpose
This file enables the three Flang example plugin subdirectories that demonstrate frontend plugin integration.

## Important APIs/Data Structures
Important CMake commands, targets, and generated variables include:
- `add_subdirectory`
- `PrintFlangFunctionNames`
- `FlangOmpReport`
- `FeatureList`

## Control Flow
CMake evaluates this file during Flang configuration. It expands variables, adds subdirectories or targets, configures generated files, and conditionally installs targets according to LLVM build options.

## Dependencies
The file depends on CMake itself plus LLVM/Flang CMake helpers and generated dependencies named in the source:
- `the surrounding Flang/LLVM CMake build`

## Integration Points
Integration is through the enclosing Flang CMake build: target registration, generated package files, example modules, or include-subdirectory traversal become visible to LLVM's normal configure/build/install flow.

## Risks
The risk is stale target names, missing generated dependencies, or install/build-tree divergence that appears only in certain LLVM distribution configurations.

## Test/Build Signals
Build signals are a successful CMake configure, presence of expected generated files or example plugin targets, and no missing-target errors during `ninja`/`cmake --build`.
