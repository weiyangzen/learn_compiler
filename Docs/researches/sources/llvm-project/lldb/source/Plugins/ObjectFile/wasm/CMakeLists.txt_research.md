# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/wasm/CMakeLists.txt

## Purpose
This CMake file defines LLDB's WebAssembly object-file plugin target.

## Important APIs and Data Structures
The build API is `add_lldb_library(lldbPluginObjectFileWasm PLUGIN ...)`. It compiles `ObjectFileWasm.cpp`, links LLVM `Support`, and links LLDB `lldbCore`, `lldbHost`, `lldbSymbol`, and `lldbUtility`.

## Control flow
CMake creates the Wasm plugin library target during configuration. The compiled plugin registers runtime factory and module-spec callbacks under the `wasm` plugin name.

## Dependencies
The target links LLDB core, host, symbol, and utility layers. LLVM Support is needed by the implementation's checked arithmetic, formatting, and error helpers; Wasm binary-format headers are included from LLVM source.

## Integration points
The built plugin lets LLDB recognize wasm modules, create sections for code, debug, names, and data segments, and expose name-section symbols.

## Risks
Future implementation expansion may require additional LLVM components beyond Support. Since Wasm address semantics differ from native object files, build success should be paired with runtime tests for load address behavior.

## Test/Build Signals
Build signals are successful compilation/linkage of `lldbPluginObjectFileWasm`. Runtime signals include module-spec discovery for `wasm32-unknown-unknown-wasm`, section decoding, symbol parsing from name sections, and external debug info detection.
