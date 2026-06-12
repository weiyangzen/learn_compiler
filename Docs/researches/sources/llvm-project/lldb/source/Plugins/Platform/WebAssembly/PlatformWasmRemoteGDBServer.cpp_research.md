# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/PlatformWasmRemoteGDBServer.cpp

## Purpose
Implements the Wasm-specific remote GDB server platform adapter.

## Important APIs/data structures
Defines the destructor and `GetDefaultProcessPluginName`, returning `wasm`.

## Control flow
When the inherited remote-gdb platform creates or connects to processes, this override makes `wasm` the default process plugin.

## Dependencies
Depends on the header and inherited `PlatformRemoteGDBServer` behavior.

## Integration points
Instantiated by `PlatformWasm::ConnectRemote` and used for remote Wasm platform operations.

## Risks
The class delegates almost everything to the generic remote-gdb platform, so behavior changes in that base apply here.

## Test/build signals
Validate remote Wasm connection creates this platform and defaults to the `wasm` process plugin.
