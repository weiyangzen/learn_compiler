# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/CMakeLists.txt

## Purpose
This CMake file organizes LLDB object-container plugins and marks descendants with the `ObjectContainer` plugin kind.

## Important APIs/data structures
It uses `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND ObjectContainer)` and includes `BSD-Archive`, `Big-Archive`, `Universal-Mach-O`, and `Mach-O-Fileset`.

## Control flow
During configuration, the plugin-kind property is set before CMake descends into each object-container implementation directory.

## Dependencies
It depends on the listed subdirectories and LLDB's plugin-aware CMake functions.

## Integration points
The file connects archive and Mach-O container readers to the LLDB build. It is the parent that ensures generated plugin registration and grouping treat these libraries as object-container plugins.

## Risks
Adding or removing plugin subdirectories here directly changes which container formats LLDB can build. Misclassification of plugin kind could affect generated plugin initialization.

## Test/build signals
A normal LLDB configure should enumerate all four subdirectories. Build failures in any child plugin are surfaced through this parent.
