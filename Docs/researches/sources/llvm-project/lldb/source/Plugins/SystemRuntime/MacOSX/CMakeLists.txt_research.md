# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/MacOSX/CMakeLists.txt

## Purpose
Defines the LLDB plugin library target for the MacOSX system runtime support. It groups the libdispatch/libBacktraceRecording handlers, the main `SystemRuntimeMacOSX` implementation, and abort-with-payload frame recognition into one plugin.

## Important APIs/data structures
- `add_lldb_library(lldbPluginSystemRuntimeMacOSX PLUGIN ...)`: creates the plugin target.
- Source list includes the four AppleGet* handlers, `SystemRuntimeMacOSX.cpp`, and `AbortWithPayloadFrameRecognizer.cpp`.
- `LINK_LIBS` lists LLDB component libraries and helper plugins required by the target.

## Control flow
CMake declares the plugin target and its implementation files, then links it against LLDB breakpoint/core/expression/host/symbol/target/utility/value-object libraries and process/type-system helper plugins. There is no conditional logic in this file.

## Dependencies
Depends on LLDB's CMake helper macro `add_lldb_library`. Link dependencies include `lldbPluginProcessUtility` for `HistoryThread`/register history support and `lldbPluginTypeSystemClang` for injected utility-function type work.

## Integration points
The resulting plugin exposes `SystemRuntimeMacOSX::Initialize`/`Terminate` via LLDB plugin registration. It is included in the broader LLDB plugin build graph and supplies Darwin system-runtime behavior to targets that load it.

## Risks
Missing a source file here would silently remove functionality from the plugin even if headers compile elsewhere. Link dependency drift is likely when implementation files add new LLDB subsystem usage.

## Test/build signals
Primary signal is successful construction of `lldbPluginSystemRuntimeMacOSX`. Darwin LLDB tests for dispatch queues, queue items, extended backtraces, and abort payload recognition validate that this target is linked and registered correctly.
