# Research: sources/llvm-project/lldb/include/lldb/Host/LockFile.h

## Purpose
Selects the platform-specific file-lock implementation type.

## Important APIs/Data Structures
`LockFile` typedefs to `LockFileWindows` or `LockFilePosix` based on platform macros.

## Control Flow
Consumers include this wrapper and instantiate `LockFile`; locking behavior is supplied by the platform implementation.

## Dependencies
Depends on Windows or POSIX lock-file headers.

## Integration Points
Used by host code needing advisory read/write locks around files.

## Risks
Lock semantics differ across platforms, especially advisory versus mandatory behavior and byte-range support.

## Test/Build Signals
Build on each platform plus lock acquisition/release contention tests through the selected type.
