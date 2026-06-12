# Research: sources/llvm-project/lldb/source/Host/windows/ProcessRunLock.cpp

## Purpose
Implements Windows `ProcessRunLock` using slim reader/writer locks to coordinate operations that should only proceed while a process is stopped.

## Important APIs/Data Structures
The file wraps `SRWLOCK` through `lldb::rwlock_t`. Important methods are the constructor/destructor, `ReadTryLock`, `ReadUnlock`, `SetRunning`, and `SetStopped`, with helper functions for shared/exclusive lock operations.

## Control Flow
Construction allocates and initializes an `SRWLOCK`. `ReadTryLock` acquires the shared lock and returns true only if `m_running` is false; otherwise it releases and returns false. `SetRunning` and `SetStopped` take the exclusive lock, update `m_running`, return whether the state changed, and release the lock.

## Dependencies
Depends on `lldb/Host/ProcessRunLock.h` and Windows SRW lock APIs.

## Integration Points
Used by process control code that needs to block memory/register operations while the process is running and allow them while stopped.

## Risks
`ReadTryLock` is not a nonblocking SRW acquisition; it blocks until it can acquire the shared lock, then conditionally succeeds based on `m_running`. SRW locks are not recursive. The raw allocation requires destructor cleanup and no copying.

## Test/Build Signals
Tests should cover stopped-state read locking, running-state rejection, state transition return values, and concurrent readers/writers. Build signals are Windows Vista-or-newer SRW lock support.
