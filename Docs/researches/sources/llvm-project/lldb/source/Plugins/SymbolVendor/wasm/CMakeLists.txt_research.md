# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/wasm/CMakeLists.txt

## Purpose
Builds the WebAssembly symbol vendor plugin.

## Important APIs/data structures
Uses `add_lldb_library(lldbPluginSymbolVendorWasm PLUGIN ...)` with `SymbolVendorWasm.cpp`. Links `lldbCore`, `lldbHost`, `lldbSymbol`, and `lldbPluginObjectFileWasm`.

## Control flow
Included from the parent symbol-vendor CMake file and compiled as a plugin.

## Dependencies
Requires the wasm object-file plugin for format checks and external debug-info metadata.

## Integration points
Produces plugin `WASM`, which attaches external wasm debug modules advertised by the original module.

## Risks
Missing object-file plugin linkage would break format-specific APIs such as `GetExternalDebugInfoFileSpec`.

## Test/build signals
Build should produce the wasm vendor. Tests should cover modules with and without `external_debug_info` custom sections.
