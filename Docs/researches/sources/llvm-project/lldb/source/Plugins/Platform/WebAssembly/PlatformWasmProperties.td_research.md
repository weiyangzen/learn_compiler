# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/PlatformWasmProperties.td

## Purpose
Defines user settings for the generic WebAssembly platform runtime launcher.

## Important APIs/data structures
Declares global properties under `platform.plugin.wasm`: `runtime-path`, `port-arg`, and `runtime-args`.

## Control flow
LLDB TableGen generates property descriptors, enum indices, and JSON. `PlatformWasm.cpp` reads generated properties through `PluginProperties`.

## Dependencies
Includes LLDB `PropertiesBase.td` and depends on the WebAssembly CMake TableGen rules.

## Integration points
These settings determine which runtime binary is launched, how LLDB passes the selected GDB remote port to it, and which extra runtime arguments are appended.

## Risks
`port-arg` is concatenated directly with the chosen port, so users must include any required separator or spacing in the setting.

## Test/build signals
Validate generated files, `settings set/show platform.plugin.wasm.*`, runtime launch argument construction, and error reporting for missing runtime path.
