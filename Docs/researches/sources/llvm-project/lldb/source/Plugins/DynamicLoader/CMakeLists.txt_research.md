# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/CMakeLists.txt

## Purpose
Defines the DynamicLoader plugin group and enumerates dynamic-loader plugin subdirectories.

## Important APIs and Data Structures
Sets `LLDB_PLUGIN_KIND` to `DynamicLoader`, acceptable plugin dependencies to `ObjectFile`, and tolerated dependencies to `Process` and `TypeSystem`. Adds subdirectories for Darwin-Kernel, FreeBSD-Kernel, MacOSX-DYLD, POSIX-DYLD, Static, Hexagon-DYLD, Windows-DYLD, and wasm-DYLD.

## Control flow
CMake marks this directory as a DynamicLoader plugin group, declares dependency-policy metadata for child plugins, then descends into each dynamic-loader implementation directory.

## Dependencies
Depends on LLDB's plugin-dependency validation infrastructure and all listed child CMake files. The tolerated `Process` dependency acknowledges a Process/DynamicLoader cycle.

## Integration points
Reached from the top-level Plugins CMake file. It controls which dynamic-loader plugins are built and how dependency validation treats their links.

## Risks
Dependency policy here affects every child dynamic-loader plugin. Removing a subdirectory disables platform loader behavior; tightening tolerated dependencies without untangling cycles can break configuration.

## Test/Build Signals
CMake configuration should produce dynamic-loader plugin targets for all listed children. Runtime plugin definitions should include the dynamic-loader implementations built from those directories.
