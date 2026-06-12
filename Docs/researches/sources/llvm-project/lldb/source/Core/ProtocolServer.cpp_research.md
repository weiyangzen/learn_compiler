# Research: sources/llvm-project/lldb/source/Core/ProtocolServer.cpp

## Purpose
`ProtocolServer.cpp` implements singleton-style access to LLDB protocol server plugins. It creates protocol server instances on demand from `PluginManager`, lists supported protocol names, and terminates all active protocol servers.

## Important APIs/Data Structures
- `Servers()` returns references to a static `llvm::StringMap<ProtocolServerUP>` and a static `std::mutex`.
- `ProtocolServer::GetOrCreate(llvm::StringRef name)` returns an existing server by name or creates one with `PluginManager::GetProtocolCreateCallbackForPluginName`.
- `ProtocolServer::GetSupportedProtocols()` enumerates registered protocol-server plugin names by index through `PluginManager::GetProtocolServerPluginNameAtIndex`.
- `ProtocolServer::Terminate()` stops every active server, joins all stop errors with `llvm::joinErrors`, clears the map, and returns the aggregate error.

## Control Flow
`GetOrCreate` locks the static mutex, searches the map, and returns the existing pointer when present. If absent, it asks `PluginManager` for a creation callback under the same protocol name. A callback result is inserted with `try_emplace`, and the stored pointer is returned. Missing callbacks produce `nullptr`.

`GetSupportedProtocols` increments an index until `PluginManager` returns an empty name. `Terminate` locks the map, calls `Stop` on each instance, accumulates any errors, clears the map, and returns either success or joined errors.

## Dependencies
The file depends on `ProtocolServer.h`, `PluginManager.h`, LLVM `Error`, `StringMap`, and standard mutex/vector behavior through the headers. Protocol creation callbacks and ownership aliases come from LLDB plugin interfaces.

## Integration Points
`PluginManager.cpp` owns registration, unregistration, name enumeration, and callback lookup for protocol server plugins. Concrete protocol server implementations provide the create callbacks and implement `Stop`. LLDB shutdown code can call `ProtocolServer::Terminate` to stop all active protocol servers and collect failures.

## Risks
- `GetOrCreate` assumes create callbacks return non-null `ProtocolServerUP`; a null unique pointer would still be inserted and then dereferenced by callers expecting a live server.
- `Terminate` calls `Stop` while holding the global server mutex, so `Stop` implementations must not call back into `GetOrCreate` or other operations needing the same mutex.
- Returned raw pointers remain valid only until `Terminate` clears the map.
- Supported protocol enumeration reflects registered plugins, not necessarily already-created or successfully-started servers.

## Test/Build Signals
Build validation covers protocol-server plugin callback declarations and LLVM error joining. Tests should cover lookup miss, create-once behavior, repeated retrieval returning the same pointer, supported protocol enumeration until empty sentinel, termination clearing state, and aggregation of multiple `Stop` errors.
