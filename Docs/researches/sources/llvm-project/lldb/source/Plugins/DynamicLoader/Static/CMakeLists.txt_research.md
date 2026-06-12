# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Static/CMakeLists.txt

## Purpose
This CMake file declares the `lldbPluginDynamicLoaderStatic` plugin library and its single implementation source, `DynamicLoaderStatic.cpp`.

## Important APIs and Data Structures
The main API is the `add_lldb_library(... PLUGIN ...)` invocation. It lists the source file and links against `lldbCore`, `lldbHost`, `lldbSymbol`, `lldbTarget`, and `lldbUtility`.

## Control flow
At configure/generate time, LLDB's CMake macros create a plugin target from this declaration. The source list feeds compilation, while `LINK_LIBS` controls LLDB library dependencies.

## Dependencies
The static dynamic-loader plugin depends on core module handling, host support, symbol/object-file support, target state, and utility types. No LLVM component dependencies are declared here.

## Integration points
The target participates in LLDB's plugin build and registration system through the `PLUGIN` keyword and the implementation's registration calls.

## Risks
A missing dependency here can show up as a compile or link failure when `DynamicLoaderStatic.cpp` includes or calls APIs from another LLDB library. Adding sources without updating this file would omit them from the plugin target.

## Test/build signals
The primary signal is successful CMake generation and linking of `lldbPluginDynamicLoaderStatic`. Runtime validation comes from plugin-selection tests for raw/static images and unknown-OS targets.
