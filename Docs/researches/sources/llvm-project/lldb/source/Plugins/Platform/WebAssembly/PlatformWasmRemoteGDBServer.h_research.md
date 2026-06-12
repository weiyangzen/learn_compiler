# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/PlatformWasmRemoteGDBServer.h

## Purpose
Declares the Wasm remote GDB server platform adapter.

## Important APIs/data structures
`PlatformWasmRemoteGDBServer` derives from `platform_gdb_server::PlatformRemoteGDBServer` and overrides `GetDefaultProcessPluginName`.

## Control flow
The class is a small specialization whose implementation supplies the Wasm process plugin name while inherited code handles remote-gdb platform behavior.

## Dependencies
Includes the generic remote-gdb platform header.

## Integration points
Used by `PlatformWasm` to back `ConnectRemote`.

## Risks
Copying is disabled; instances are intended to be owned through platform smart pointers.

## Test/build signals
Compile checks should validate override compatibility. Runtime checks should confirm default process plugin selection.
