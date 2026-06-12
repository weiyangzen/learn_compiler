# Research: sources/llvm-project/lldb/source/Plugins/Platform/WebAssembly/PlatformWasm.cpp

## Purpose
Implements the generic WebAssembly platform that launches a configured Wasm runtime and connects LLDB to a Wasm process plugin or remote GDB server.

## Important APIs/data structures
Defines generated property access for runtime path, runtime args, and port argument; plugin lifecycle/debugger setting registration; architecture support; free TCP port discovery; attach/debug; and `ConnectRemote`.

## Control flow
Initialization also registers `PlatformWebInspectorWasm`. Factory selection accepts forced creation or wasm32/wasm64 triples. Local debug launch verifies the runtime path, binds an available port, builds runtime arguments with the debug port, clears native-inapplicable launch flags, launches the runtime, creates a `ProcessWasm`, and connects to `connect://localhost:<port>`. Remote attach/debug delegate to `m_remote_platform_sp`; remote connection creates `PlatformWasmRemoteGDBServer`.

## Dependencies
Depends on generated property includes, `PlatformWasmRemoteGDBServer`, `PlatformWebInspectorWasm`, `ProcessWasm`, `TCPSocket`, `Host`, `FileSystem`, launch info, plugin manager, and LLVM error helpers.

## Integration points
Settings under `platform.plugin.wasm` control runtime launch. Uses process plugin `wasm` for local runtime debugging and remote-gdb platform for connected remote Wasm platforms.

## Risks
The free port can be taken between discovery and runtime bind. Runtime exit handling improves errors only after monitor callback fires. Attach is unsupported unless a remote platform is connected.

## Test/build signals
Validate wasm triple auto-selection, runtime path errors, port-arg formatting, runtime launch arguments, connection success/failure, PTY forwarding, and remote delegation.
