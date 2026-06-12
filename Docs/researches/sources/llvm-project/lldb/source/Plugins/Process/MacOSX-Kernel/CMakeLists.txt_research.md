# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/CMakeLists.txt

## Purpose
This CMake file defines the Darwin-only LLDB `lldbPluginProcessMacOSXKernel` process plugin and the TableGen-generated property artifacts used by the KDP remote plugin.

## Important APIs/data structures
The important build declarations are three `lldb_tablegen` invocations for `ProcessKDPProperties.inc`, `ProcessKDPPropertiesEnum.inc`, and `ProcessKDPProperties.json`, plus `add_lldb_library(... PLUGIN ...)` for the KDP communication, process, thread, register-context, and log sources.

## Control flow
CMake always defines the property generation targets, then conditionally builds the plugin only when `CMAKE_SYSTEM_NAME` matches `Darwin`. The plugin target links against LLDB core libraries, Darwin-kernel/static dynamic loader plugins, and ProcessUtility, and depends on the generated property definition and enum targets.

## Dependencies
The file depends on LLDB's CMake macros, TableGen support, Darwin platform builds, and source files in this directory. Link dependencies include `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, `lldbPluginDynamicLoaderDarwinKernel`, `lldbPluginDynamicLoaderStatic`, and `lldbPluginProcessUtility`.

## Integration points
The generated property headers are included by `ProcessKDP.cpp` to expose `plugin.process.kdp-remote` settings. The library target is the registration unit for the MacOSX kernel process plugin.

## Risks
Non-Darwin builds still need property generation to remain valid. Missing generated dependencies would make `ProcessKDP.cpp` include stale or absent property headers. Link dependency drift can surface only on Darwin builds.

## Test/build signals
Build signals are successful TableGen generation and successful Darwin plugin link. Non-Darwin configurations should skip the plugin target cleanly while still accepting the CMake file.
