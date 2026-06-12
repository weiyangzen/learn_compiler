# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Windows-DYLD/CMakeLists.txt

## Purpose
This CMake file declares the `lldbPluginDynamicLoaderWindowsDYLD` plugin library for Windows dynamic-loader support.

## Important APIs and Data Structures
It uses `add_lldb_library(... PLUGIN ...)`, lists `DynamicLoaderWindowsDYLD.cpp`, declares LLVM components `Support` and `TargetParser`, and links LLDB libraries `lldbCore` and `lldbTarget`.

## Control flow
CMake consumes this declaration to build and link the plugin target. Component and library lists must match the implementation's use of triples, disassembly-related target APIs, modules, process state, and logging.

## Dependencies
The build depends on LLVM support/target parser and LLDB core/target libraries.

## Integration points
The target is integrated with LLDB's plugin infrastructure via the `PLUGIN` library declaration and the implementation's plugin registration.

## Risks
Missing link dependencies can surface as platform-specific link errors. Adding implementation files without updating the source list would leave code uncompiled.

## Test/build signals
Primary signals are successful CMake generation and linking of the Windows DYLD plugin. Runtime signals come from Windows attach/launch and module load/unload tests.
