# Research: sources/llvm-project/lldb/source/Host/common/FileSystem.cpp

## Purpose
`FileSystem.cpp` implements LLDB's host filesystem facade on top of LLVM VFS. It centralizes status queries, directory traversal, path resolution, memory-buffer creation, executable lookup, home-directory control, file opening, and removal.

## Important APIs and Data Structures
`FileSystem::Instance`, `Terminate`, and `InstanceImpl` manage a singleton optional instance. Query APIs include `DirBegin`, `GetStatus`, `GetModificationTime`, `GetByteSize`, `GetPermissions`, `Exists`, `Readable`, `IsDirectory`, and `IsLocal`. Mutation and resolution APIs include `EnumerateDirectory`, `MakeAbsolute`, `GetRealPath`, `Resolve`, `ResolveExecutableLocation`, `SetHomeDirectory`, `Open`, and `RemoveFile`.

## Control Flow
Most methods validate `FileSpec` inputs, then delegate to `m_fs`, the LLVM VFS object. `Resolve` expands tilde through `m_tilde_resolver`, tries to make the path absolute, and only forces absolute output when requested or when the absolute path exists. `EnumerateDirectory` walks recursively and filters entries by type before invoking the callback; the callback can quit or prevent recursion. `Open` converts LLDB open options to OS flags and permission mode, calls the filesystem's open hook through `RetryAfterSignal`, and wraps the descriptor in a `NativeFile`.

## Dependencies
This file depends heavily on LLVM `vfs`, `sys::fs`, `sys::path`, `MemoryBuffer`, and `findProgramByName`. It uses LLDB `DataBufferLLVM`, `File`, `FileSpec`, and tilde resolver support. POSIX and Windows headers provide open flags, terminal checks, and platform-specific binary/open behavior.

## Integration Points
Most LLDB host code reaches filesystem state through this facade rather than directly using LLVM or POSIX APIs. `HostInfoBase` uses it for temp and home paths, `FileCache` uses it to open files, `MonitoringProcessLauncher` resolves executables, and `ProcessLaunchInfo` uses `/dev/null` and pty paths through this layer.

## Risks
The singleton must be initialized before users call `Instance`; `Terminate` asserts if called twice. `Resolve` leaves non-existing paths relative unless forced, which is intentional but easy to misunderstand. Buffer creation treats non-local files as volatile, which can alter memory-buffer behavior. Open-option conversion has platform branches such as `O_NOFOLLOW`, `O_CLOEXEC`, and `O_BINARY`.

## Test/Build Signals
Tests should exercise tilde expansion, relative/absolute resolution, VFS-backed status queries, recursive enumeration callbacks, executable lookup through PATH, open flag translation, permission mode translation, and removal. Build signals include Windows vs POSIX open semantics and availability of LLVM VFS support.
