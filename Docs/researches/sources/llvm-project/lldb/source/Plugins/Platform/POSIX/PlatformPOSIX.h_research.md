# Research: sources/llvm-project/lldb/source/Plugins/Platform/POSIX/PlatformPOSIX.h

## Purpose
Declares the shared POSIX remote-aware platform base class.

## Important APIs/data structures
`PlatformPOSIX` derives from `RemoteAwarePlatform` and declares file transfer, connection options, remote signals, attach/debug, connection lifecycle, dynamic image load/unload, dylib naming, libdl expression evaluation, and utility-function creation. It stores rsync, ssh, caching option groups and a per-command-interpreter option map.

## Control flow
The interface allows subclasses to inherit generic POSIX behavior while overriding platform-specific architecture, mmap, signal, and debug policies.

## Dependencies
Includes LLDB interpreter options and `RemoteAwarePlatform`; uses LLDB `Status`, `FileSpec`, `ProcessLaunchInfo`, `Debugger`, `Target`, `ValueObject`, and LLVM `StringRef` in signatures.

## Integration points
Inherited by NetBSD and OpenBSD in this work group and by other POSIX platforms elsewhere. It bridges platform operations to remote-gdb and target expression infrastructure.

## Risks
Option storage is keyed by raw `CommandInterpreter *`, so lifecycle assumptions matter. Subclasses inherit powerful expression-based loading behavior that may not fit every POSIX target.

## Test/build signals
Compile checks should cover subclass overrides and link dependencies. Runtime checks should exercise connection option creation, file transfer, attach/debug, and image load/unload paths.
