# Research: sources/llvm-project/lldb/source/Plugins/Process/wasm/CMakeLists.txt

## Purpose
Defines the build target for the WebAssembly process plugin.

## Important APIs and Data Structures
Uses `add_lldb_library(lldbPluginProcessWasm PLUGIN ...)` with `ProcessWasm.cpp`, `RegisterContextWasm.cpp`, `ThreadWasm.cpp`, and `UnwindWasm.cpp`. It links `lldbCore` and the LLVM `Support` component.

## Control Flow
CMake collects the four source files into one LLDB plugin target and lets the surrounding LLDB plugin system handle registration and load behavior.

## Dependencies
Depends on LLDB's CMake functions and on transitive targets that provide gdb-remote process classes, target classes, utility classes, and support libraries.

## Integration Points
Integrates the wasm plugin into the LLDB plugin build graph so `ProcessWasm::Initialize` can register the runtime plugin at startup.

## Risks
The target only lists `lldbCore` explicitly, so missing transitive dependencies or changes in source includes can surface as link failures. Omitting a source file would break registration, register access, or unwinding.

## Test/Build Signals
Build success of `lldbPluginProcessWasm` is the primary signal. Useful checks are plugin discovery, wasm process creation, register context construction, and unwinder linkage.
