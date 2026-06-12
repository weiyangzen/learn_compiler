# Research: sources/llvm-project/lldb/source/Plugins/SymbolLocator/Debuginfod/CMakeLists.txt

## Purpose
Builds the Debuginfod symbol locator plugin and generates its setting metadata.

## Important APIs/data structures
Runs `lldb_tablegen` for property definitions, property enum definitions, and JSON output from `SymbolLocatorDebuginfodProperties.td`. Builds `lldbPluginSymbolLocatorDebuginfod` from `SymbolLocatorDebuginfod.cpp`.

## Control flow
CMake first defines generation targets for `.inc` and `.json` property artifacts, then declares the plugin library and adds dependencies on generated property targets.

## Dependencies
Links `lldbCore`, `lldbHost`, `lldbSymbol`, `LLVMDebuginfod`, and `LLVMHTTP`. Depends on LLDB TableGen infrastructure.

## Integration points
The generated includes are consumed by the C++ plugin's `PluginProperties`; the library registers with the `SymbolLocator` plugin manager.

## Risks
Omitting generated dependencies can produce parallel-build races. Link dependencies must include both Debuginfod and HTTP because the implementation initializes HTTP and calls Debuginfod download/cache APIs.

## Test/build signals
Successful build should generate property includes and link the plugin. Configuration tests should confirm JSON and enum generation targets exist.
