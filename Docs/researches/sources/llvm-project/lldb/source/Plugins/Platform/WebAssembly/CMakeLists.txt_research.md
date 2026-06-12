# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/CMakeLists.txt

## Purpose
Builds the WebAssembly LLDB platform plugin and generates its setting metadata.

## Important APIs/data structures
Runs TableGen for `PlatformWasmProperties.td`, then builds `lldbPluginPlatformWasm` from `PlatformWasm.cpp`, `PlatformWasmRemoteGDBServer.cpp`, and `PlatformWebInspectorWasm.cpp`.

## Control flow
Property generation targets are defined before the plugin target. The plugin links LLDB core, host, target, utility libraries and LLVM Support, then depends on generated property `.inc` targets.

## Dependencies
Depends on LLDB TableGen, LLDB core/host/target/utility libraries, and LLVM Support.

## Integration points
Generated property includes are used by `PlatformWasm.cpp`. The target packages both the generic Wasm runtime-launch platform and WebInspector-specific platform.

## Risks
The generated JSON target is declared but not in plugin dependencies. Build environments must support all three source files and their platform-specific requirements.

## Test/build signals
Build validation should verify generated property files and successful compilation/linking of the WebAssembly platform plugin.
