# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_mutex.cpp

## Purpose
This file implements TSan's synchronization semantics for mutex-like objects. It tracks creation/destruction, lock/unlock and read-lock variants, deadlock-detector integration, vector-clock acquire/release edges, misuse reporting, and sleep-based synchronization bookkeeping.

## Important APIs/data structures
- `Callback` adapts TSan thread state to the deadlock detector by providing current stack ids and unique tids.
- Core mutex APIs are `MutexCreate`, `MutexDestroy`, `MutexPreLock`, `MutexPostLock`, `MutexUnlock`, `MutexPreReadLock`, `MutexPostReadLock`, `MutexReadUnlock`, `MutexReadOrWriteUnlock`, `MutexRepair`, and `MutexInvalidAccess`.
- Generic synchronization APIs are `Acquire`, `AcquireGlobal`, `Release`, `ReleaseStore`, `ReleaseStoreAcquire`, `IncrementEpoch`, and `AfterSleep`.
- Reporting helpers include `ReportMutexMisuse`, `ReportDeadlock`, and `ReportDestroyLocked`.
- The implementation uses `SyncVar` state from the meta map, per-thread `MutexSet`, `VectorClock`, `FastState`, and the deadlock detector interfaces `DDCallback` and `DDReport`.

## Control flow
Lock acquisition paths typically touch application memory atomically for race visibility, enter the slot-protected `SyncVar`, record the lock in the trace before mutating `thr->mset`, update ownership/recursion flags, merge clocks on first acquisition, and optionally notify the deadlock detector both before and after lock acquisition. Unlock paths mirror that flow: they trace the unlock, validate ownership, release clocks into the `SyncVar`, possibly increment the epoch, and generate misuse or deadlock reports if needed. Destroy and invalid-access paths convert mutex state into explicit reports. `Acquire`/`Release` APIs expose the same happens-before machinery for interceptor-defined synchronization not modeled as locks.

## Dependencies
This file depends on stack depot, symbolization, report types, synchronization metadata, common flags, and the runtime core in `tsan_rtl.h`. It also depends on deadlock detector interfaces from sanitizer common.

## Integration points
Interceptors for pthreads and other synchronization primitives call these functions. The trace events emitted here are later consumed by stack restoration and reporting. Deadlock reports created here are rendered by `tsan_report.cpp`, and clock operations interact directly with per-thread and per-sync state owned by `tsan_rtl.cpp` and the meta map.

## Risks
Synchronization semantics are a major correctness boundary. Ordering mistakes between trace emission and mutex-set mutation can corrupt restored stacks. Ownership, recursion, or clock-update bugs can either suppress real races or invent impossible ones. The deadlock detector paths are especially sensitive because they mix external graph state with TSan's own slot locking discipline.

## Test/build signals
Behavior is shaped by runtime flags such as `detect_deadlocks`, `report_mutex_bugs`, `report_destroy_locked`, and `second_deadlock_stack`. The file contains many `CHECK`s and conditional Apple scopes to avoid symbolizer deadlocks, which are clear runtime validation signals. Go builds also intentionally skip some misuse reporting, indicating target-dependent test expectations.
