# Research: sources/llvm-project/lldb/source/Plugins/Architecture/AArch64/CMakeLists.txt

## Purpose
Defines the build target for the AArch64 architecture plugin.

## Important APIs and Data Structures
Uses `add_lldb_library(lldbPluginArchitectureAArch64 PLUGIN ...)` with `ArchitectureAArch64.cpp` as its source.

## Control flow
CMake configures a plugin library and attaches link dependencies. The parent Architecture CMake file adds this directory, making the plugin part of the LLDB plugin build.

## Dependencies
Links LLVM `Support` and LLDB libraries `lldbPluginProcessUtility`, `lldbCore`, `lldbTarget`, and `lldbUtility`.

## Integration points
The target contributes `lldbPluginArchitectureAArch64` to LLDB's plugin registry and must match the plugin code's `LLDB_PLUGIN_DEFINE(ArchitectureAArch64)` and registration functions.

## Risks
Missing `lldbPluginProcessUtility` would break the MTE memory-tag manager dependency. Missing `lldbTarget` or `lldbUtility` would break register and target support used by the implementation.

## Test/Build Signals
Successful CMake generation and build of `lldbPluginArchitectureAArch64` are the main signals. Runtime plugin listing should show the AArch64 architecture plugin available.
