# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/JSON/CMakeLists.txt

## Purpose
This CMake file defines the LLDB JSON symbol-file plugin target. It builds `SymbolFileJSON.cpp` as a plugin library that can read symbols from LLDB's JSON object-file representation.

## Important APIs/data structures
The target is `lldbPluginSymbolFileJSON` created with `add_lldb_library(... PLUGIN ...)`. It contains one source file, `SymbolFileJSON.cpp`, and links against `lldbCore` and `lldbSymbol`.

## Control flow
During configuration, LLDB's CMake infrastructure registers the plugin library and its dependencies. During build, the single implementation file is compiled and linked into the plugin target.

## Dependencies
The only explicit LLDB link dependencies are `lldbCore` and `lldbSymbol`. The plugin also depends indirectly on object-file JSON support through the implementation.

## Integration points
The target integrates with LLDB's plugin build system. The implementation uses `LLDB_PLUGIN_DEFINE` and plugin-manager registration, so the CMake target must be present for the plugin to be available.

## Risks
Because the CMake target links a small dependency set, adding implementation features that use more LLDB components may require updating `LINK_LIBS`. Missing dependencies can surface as link failures on some platforms.

## Test/build signals
Build signals include the `lldbPluginSymbolFileJSON` target compiling and linking. Runtime signals include the JSON symbol-file plugin registering and being selected for `ObjectFileJSON`.
