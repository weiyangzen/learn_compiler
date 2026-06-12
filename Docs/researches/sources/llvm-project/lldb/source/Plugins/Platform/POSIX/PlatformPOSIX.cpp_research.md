# Research: sources/llvm-project/lldb/source/Plugins/Platform/POSIX/PlatformPOSIX.cpp

## Purpose
Implements shared POSIX platform behavior for remote-aware file transfer, connection setup, attach/launch, and dynamic library loading.

## Important APIs/data structures
Defines constructor/destructor, connection option aggregation, `PutFile`, `GetFile`, `ConnectRemote`, `DisconnectRemote`, `Attach`, `DebugProcess`, trap handlers, `EvaluateLibdlExpression`, `MakeLoadImageUtilityFunction`, `DoLoadImage`, `UnloadImage`, `GetLibdlFunctionDeclarations`, and dylib name formatting. Key data comes from rsync/ssh/cache option groups and inherited `m_remote_platform_sp`.

## Control flow
File transfer uses local `cp` for host mode, rsync when configured for remote mode, then falls back to block-by-block platform file IO. Remote connection lazily creates a `remote-gdb-server` platform and applies rsync/ssh/cache settings. Host attach and launch create `gdb-remote` processes and wire listeners/PTYs. Dynamic image loading builds or reuses a target utility function wrapping `dlopen`, writes arguments and buffers into target memory, executes the function, records image tokens, and unloads via `dlclose` expression.

## Dependencies
Depends on `PlatformRemoteGDBServer`, `TypeSystemClang`, expression/utility function infrastructure, `Host`, `FileCache`, `ProcessLaunchInfo`, `Process`, `Thread`, `DynamicLoader`, `PseudoTerminal`, and LLVM scope-exit utilities.

## Integration points
Base class for POSIX-derived platform plugins. Connects to the GDB remote platform, delegates remote attach/launch to it, and uses process utility-function caching for `dlopen`.

## Risks
Shell command construction for `cp`, `chown`, and rsync is string-based and path quoting is limited. `DoLoadImage` has many target-memory allocation paths where cleanup correctness matters. Expression-based `dlopen` depends on a valid execution thread and TypeSystemClang availability.

## Test/build signals
Validate local/remote file transfer paths, rsync fallback, remote connection options, host launch/attach with gdb-remote, PTY setup, `dlopen` with and without search paths, failure cleanup, and `dlclose` image-token reset.
