# Research: sources/llvm-project/lldb/include/lldb/Host/ProcessRunLock.h

## Purpose
Declares a lock used to coordinate operations that require a process to be stopped against transitions to running state.

## Important APIs/Data Structures
`ProcessRunLock` with `ReadTryLock`, `ReadUnlock`, `SetRunning`, `SetStopped`, and RAII helper `ProcessRunLocker` with `TryLock`, `Unlock`, move behavior, and validity.

## Control Flow
Clients acquire a read lock before accessing stopped-process state. `SetRunning` blocks or prevents new readers while the process runs; `SetStopped` reopens access. The RAII locker releases automatically.

## Dependencies
Uses cstdint, ctime, and LLDB defines.

## Integration Points
Used by process/thread code to guard memory/register/stack operations that are only safe while stopped.

## Risks
Incorrect lock transitions can allow stopped-only reads while running or deadlock state changes. RAII move/unlock logic must avoid double unlock.

## Test/Build Signals
Tests should cover read lock success/failure across running/stopped transitions, RAII move/destruction, and repeated unlock edge cases.
