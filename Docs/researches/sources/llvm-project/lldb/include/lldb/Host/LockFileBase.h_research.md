# Research: sources/llvm-project/lldb/include/lldb/Host/LockFileBase.h

## Purpose
Declares the common base class for byte-range file locking.

## Important APIs/Data Structures
`LockFileBase`, `IsLocked`, `WriteLock`, `TryWriteLock`, `ReadLock`, `TryReadLock`, `Unlock`, virtual `Do*` platform hooks, and helper `DoLock`.

## Control Flow
Public lock methods validate state and dispatch to platform-specific virtual hooks. Successful locks update internal locked state; `Unlock` releases it.

## Dependencies
Uses `Status` and `std::function` for lock operation dispatch.

## Integration Points
Base for `LockFilePosix`/`LockFileWindows` selected by `LockFile.h`.

## Risks
`m_locked` must reflect actual OS lock state, including failed partial operations. Try-lock and blocking-lock behavior varies by host.

## Test/Build Signals
Tests should cover read/write locks, try-lock failure under contention, unlock without lock, invalid file descriptors, and range parameters.
