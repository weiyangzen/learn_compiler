# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Hexagon-DYLD/CMakeLists.txt

## Purpose
This build file defines the LLDB plugin library for Hexagon DYLD dynamic loading.

## Important APIs/data structures
It calls `add_lldb_library(lldbPluginDynamicLoaderHexagonDYLD PLUGIN ...)` with two source files: `HexagonDYLDRendezvous.cpp` and `DynamicLoaderHexagonDYLD.cpp`.

## Control flow
There is no runtime control flow. CMake creates a plugin target, compiles the rendezvous parser and dynamic-loader implementation, and links the required LLDB libraries.

## Dependencies
The link dependencies are `lldbBreakpoint`, `lldbCore`, `lldbSymbol`, and `lldbTarget`. These match the plugin's use of breakpoints, modules, symbols, target section load lists, and process state.

## Integration points
The target integrates the `hexagon-dyld` plugin into LLDB's dynamic-loader plugin set. Building both source files into one plugin is required because `DynamicLoaderHexagonDYLD` owns a `HexagonDYLDRendezvous` instance.

## Risks
If dependencies drift, unresolved references will appear around breakpoint creation, target image manipulation, or symbol-table scanning. The compact link list assumes the implementation does not pull in host or utility libraries beyond transitive dependencies.

## Test/build signals
Primary signals are successful compilation and linking of `lldbPluginDynamicLoaderHexagonDYLD`. Runtime plugin registration should expose `hexagon-dyld`, and Hexagon targets should instantiate it when their target triple architecture is Hexagon.
