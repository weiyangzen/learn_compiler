# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/DebugSymbols/CMakeLists.txt

## Purpose
Builds the Darwin `lldbPluginSymbolLocatorDebugSymbols` plugin.

## Important APIs/data structures
Uses `add_lldb_library(... PLUGIN ...)` with `SymbolLocatorDebugSymbols.cpp`. Links `lldbCore`, `lldbHost`, and `lldbSymbol`.

## Control flow
This file is reached from the parent `SymbolLocator` CMake file only when `CMAKE_SYSTEM_NAME` matches Darwin. The produced plugin registers macOS DebugSymbols framework lookup callbacks.

## Dependencies
Depends on LLDB core, host, and symbol libraries. The implementation also uses macOS CoreFoundation and DebugSymbols framework symbols, so parent platform gating is required.

## Integration points
The resulting plugin contributes executable, symbol-file, download, and dSYM-bundle lookup callbacks to `PluginManager`.

## Risks
If the parent Darwin guard is removed, non-Darwin builds would fail on framework and header dependencies. Link dependencies must track any implementation expansion.

## Test/build signals
Darwin builds should produce the plugin; non-Darwin builds should skip it. Runtime tests need macOS DebugSymbols framework availability.
