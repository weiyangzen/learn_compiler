# Research: sources/llvm-project/lldb/source/Plugins/Platform/Windows/PlatformWindows.h

## Purpose
Declares the Windows platform plugin interface used by LLDB for host and remote Windows debugging.

## Important APIs/data structures
`PlatformWindows`, `CreateInstance`, plugin name/description helpers, `ConnectRemote`, `DisconnectRemote`, `DoLoadImage`, `UnloadImage`, `DebugProcess`, `Attach`, architecture enumeration, status reporting, `CanDebugProcess`, `GetFullNameForDylib`, and breakpoint opcode support.

## Control flow
The class extends `RemoteAwarePlatform`, exposing platform hooks that the implementation uses to register host/remote variants, forward remote operations, and customize Windows process and loader behavior.

## Dependencies
Depends on `RemoteAwarePlatform`, LLDB `Process`, `Target`, `Debugger`, `FileSpec`, `Status`, `UtilityFunction`, `ValueObject`, and architecture abstractions.

## Integration points
This header is the contract consumed by LLDB's plugin registry and platform selection code; process plugins and module-loading commands call through the virtual methods declared here.

## Risks
Adding virtual behavior here changes the platform ABI inside LLDB. Public data member `m_supported_architectures` is mutable implementation state, so callers must not rely on it outside platform setup.

## Test/build signals
Compilation of users including this header and successful plugin discovery for `host` or `remote-windows` are the primary build and runtime signals.
