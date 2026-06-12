# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/PlatformWebInspectorWasm.h

## Purpose
Declares the WebInspector-backed WebAssembly platform plugin.

## Important APIs/data structures
`PlatformWebInspectorWasm` derives from `PlatformWasm` and declares lifecycle methods, plugin metadata, destructor, connection/attach/debug overrides, process enumeration/query overrides, private factory, server launch/connection helpers, and `m_server_pid`.

## Control flow
The class specializes `PlatformWasm` by ensuring an auxiliary platform server exists before remote operations and by rejecting direct launch.

## Dependencies
Includes `PlatformWasm` and uses inherited LLDB process, status, argument, and architecture types.

## Integration points
Registered under `webinspector-wasm`; constructed and initialized through `PlatformWasm::Initialize`.

## Risks
The private constructor performs connection work indirectly through the implementation, so factory creation can have side effects beyond object allocation.

## Test/build signals
Compile checks should cover override signatures. Runtime checks should verify server lifecycle and remote operation delegation.
