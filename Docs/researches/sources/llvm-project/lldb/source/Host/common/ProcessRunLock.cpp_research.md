# Research: sources/llvm-project/lldb/source/Host/common/ProcessRunLock.cpp

## Purpose
`ProcessRunLock.cpp` implements a POSIX read-write lock used to guard operations that are only allowed while a process is stopped. Readers can proceed when the process is not running; writers toggle running/stopped state.

## Important APIs and Data Structures
`ProcessRunLock` stores a `pthread_rwlock_t m_rwlock` and boolean `m_running`. Methods are `ReadTryLock`, `ReadUnlock`, `SetRunning`, and `SetStopped`, with constructor/destructor initializing and destroying the rwlock.

## Control Flow
`ReadTryLock` takes a read lock, checks `m_running`, and keeps the lock held if the process is stopped, returning true. If running, it unlocks and returns false. Callers that receive true must later call `ReadUnlock`. `SetRunning` and `SetStopped` take the write lock, change `m_running`, release the lock, and return whether the state changed from the opposite value.

## Dependencies
This file is compiled only when not `_WIN32`. It depends on `ProcessRunLock.h` and POSIX pthread read-write locks.

## Integration Points
Debugger operations that inspect or mutate stopped-process state can use read locking to block transitions to running. Process resume/stop code uses write operations to flip the run state.

## Risks
The method name `ReadTryLock` is misleading because it calls blocking `pthread_rwlock_rdlock`, not `tryrdlock`. Forgetting `ReadUnlock` after a true result will block state transitions. Constructor and destructor ignore pthread error codes.

## Test/Build Signals
Tests should cover stopped read lock success, running read lock failure, required unlock behavior, state-change return values, and concurrent read/write interactions. Build signal is non-Windows POSIX pthread support.
