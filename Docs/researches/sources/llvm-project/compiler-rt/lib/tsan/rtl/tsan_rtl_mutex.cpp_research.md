# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_mutex.cpp

## Purpose
This file implements TSan synchronization modeling for mutexes, reader-writer locks, generic acquire/release operations, deadlock detection integration, mutex misuse reporting, and epoch advancement.

## Important APIs/Data Structures
Important APIs include `MutexCreate`, `MutexDestroy`, `MutexPreLock`, `MutexPostLock`, `MutexUnlock`, `MutexPreReadLock`, `MutexPostReadLock`, `MutexReadUnlock`, `MutexReadOrWriteUnlock`, `MutexRepair`, `MutexInvalidAccess`, `Acquire`, `AcquireGlobal`, `Release`, `ReleaseStore`, `ReleaseStoreAcquire`, `IncrementEpoch`, `AfterSleep`, `ReportDeadlock`, and `ReportDestroyLocked`. The `Callback` class adapts TSan thread state to the sanitizer deadlock detector.

## Control Flow
Mutex creation records sync metadata and a creation stack. Lock paths optionally run deadlock pre-lock checks, record held mutexes in the trace/mutex set, set owner/recursion metadata, and acquire write/read clocks. Unlock paths remove held mutexes, validate ownership, release clocks, increment the thread epoch, and query the deadlock detector. Destroy validates locked-state policy, resets sync metadata, imitates a free-like memory access, and reports destroy-locked when configured.

## Dependencies
The file depends on sanitizer deadlock detector interfaces, StackDepot, TSan flags, platform mappings, report types, runtime state, symbolization, and sync metadata.

## Integration Points
Pthread and other synchronization interceptors call these APIs. Race detection uses vector-clock changes made here to establish happens-before. Report construction uses `ScopedReport`, `AddMutex`, `AddStack`, `AddLocation`, and `OutputReport`.

## Risks
Mutex metadata must be protected by both slot locks and sync-var mutexes in the right order. Misuse reporting is suppressed for Go. Deadlock detector callbacks allocate report data on the stack to avoid malloc during signal contexts. Incorrect lock/unlock trace order would corrupt trace-part reconstruction.

## Test/Build Signals
Signals include tests for mutex synchronization no-race behavior, recursive locks, bad unlocks, double locks, read-lock misuse, destroy-locked reports, deadlock cycle reports with and without second stacks, generic acquire/release annotations, and sleep synchronization hints.
