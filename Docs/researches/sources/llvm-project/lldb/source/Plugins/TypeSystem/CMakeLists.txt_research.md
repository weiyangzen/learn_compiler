# Research: sources/llvm-project/lldb/source/Plugins/TypeSystem/CMakeLists.txt

## Purpose
This CMake file configures the LLDB `TypeSystem` plugin directory and adds the Clang type system plugin subdirectory.

## Important APIs/data structures
It sets `LLDB_PLUGIN_KIND` to `TypeSystem`, marks `SymbolFile` as a tolerated plugin dependency, and calls `add_subdirectory(Clang)`.

## Control flow
During CMake configuration, the directory property classifies child plugin targets as type-system plugins. The tolerated dependency property documents and permits a known dependency loop between type systems and symbol files before descending into the Clang plugin.

## Dependencies
It depends on LLDB's CMake plugin infrastructure and the `Clang` subdirectory.

## Integration points
This is the build entry point for LLDB type-system plugins, currently the Clang implementation in this listed subset.

## Risks
Removing the tolerated dependency can break configuration or plugin dependency validation because `TypeSystem` and `SymbolFile` depend on each other. Adding new type-system plugins would require additional subdirectories here.

## Test/build signals
CMake configure should set the plugin kind correctly and include the Clang type-system plugin target. Dependency validation should continue to tolerate the SymbolFile loop.
