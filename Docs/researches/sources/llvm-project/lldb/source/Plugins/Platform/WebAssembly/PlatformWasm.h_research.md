# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/PlatformWasm.h

## Purpose
Declares the generic WebAssembly remote-aware platform.

## Important APIs/data structures
`PlatformWasm` derives from `RemoteAwarePlatform` and exposes lifecycle methods, plugin metadata, user ID resolver, architecture support, debug/attach, remote connection, empty trap handlers, host-delegated mmap argument conversion, `FindFreeTCPPort`, and argument-range logging helper.

## Control flow
The constructor creates a non-host remote-aware platform. Runtime launch and remote delegation are implemented in the `.cpp`.

## Dependencies
Includes `Host`, `HostInfo`, `Platform`, and `RemoteAwarePlatform`.

## Integration points
Base class for `PlatformWebInspectorWasm` and creator of `PlatformWasmRemoteGDBServer` during remote connection.

## Risks
Mmap behavior delegates to the host platform even though the logical target is Wasm, which is appropriate for runtime-host interactions but should be validated for callers.

## Test/build signals
Compile checks should cover inheritance by `PlatformWebInspectorWasm`. Runtime checks should cover architecture list, remote connection, and debug launch.
