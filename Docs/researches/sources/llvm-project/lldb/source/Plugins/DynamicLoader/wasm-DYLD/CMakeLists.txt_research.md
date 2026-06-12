# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/wasm-DYLD/CMakeLists.txt

## Purpose
This CMake file declares the `lldbPluginDynamicLoaderWasmDYLD` plugin library for WebAssembly dynamic-loader support.

## Important APIs and Data Structures
It invokes `add_lldb_library(... PLUGIN ...)`, lists `DynamicLoaderWasmDYLD.cpp`, links LLVM `Support`, and links LLDB `lldbCore` and `lldbTarget`.

## Control flow
During build generation, LLDB's CMake macros create the wasm dynamic-loader plugin target from this source and dependency declaration.

## Dependencies
The plugin requires LLDB core/target libraries and LLVM support utilities. The implementation also includes the wasm object-file plugin, but this CMake file does not link a separate LLDB object-file library explicitly.

## Integration points
The target enters LLDB's plugin system through the plugin library declaration and implementation registration.

## Risks
Dependency drift is the main risk: new implementation calls may require additional `LINK_LIBS` or `LINK_COMPONENTS`.

## Test/build signals
Signals are successful configuration, compilation, and linking of `lldbPluginDynamicLoaderWasmDYLD`, plus wasm attach/module-loading tests.
