# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/CMakeLists.txt

## Purpose
This CMake file makes Darwin builtins exclude-list text files configure-time dependencies.

## Important APIs/Data Structures
It uses `file(GLOB filter_files ${CMAKE_CURRENT_SOURCE_DIR}/*.txt)` and appends each file to the directory `CMAKE_CONFIGURE_DEPENDS` property.

## Control Flow
CMake globs all `.txt` files in the directory, then iterates over them and records each as a configure dependency.

## Dependencies
It depends on CMake's directory properties and the surrounding Darwin builtins build logic that consumes these text files.

## Integration Points
`lib/builtins/CMakeLists.txt` adds this subdirectory on Apple builds. Changes to any exclude list should cause CMake to reconfigure.

## Risks
Only `.txt` files are tracked. Renames or non-text metadata need matching build-logic changes.

## Test/Build Signals
Touching or editing an exclude list should trigger CMake reconfiguration in Apple builtins builds.
