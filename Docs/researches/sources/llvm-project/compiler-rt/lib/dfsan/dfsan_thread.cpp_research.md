# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_thread.cpp

## Purpose
`dfsan_thread.cpp` implements DFSan thread lifecycle management. It creates per-thread runtime objects, records stack/TLS bounds, clears shadow for stack and TLS memory, manages pthread-specific destruction, and tracks the current DFSan thread.

## Important APIs/Data Structures
- `DFsanThread::Create()` allocates a zero-initialized thread object with `MmapOrDie()`.
- `SetThreadStackAndTls()` records stack and TLS bounds using sanitizer_common helpers.
- `ClearShadowForThreadStackAndTLS()` clears labels for stack, static TLS, and dynamic TLS blocks.
- `Init()` initializes stack/TLS metadata and clears labels.
- `ThreadStart()` clears DFSan TLS argument/return state before calling the user thread start routine.
- Static `pthread_key_t tsd_key` installs the destructor callback.
- Thread-local `dfsan_current_thread` stores the current `DFsanThread*`.

## Control Flow
Thread creation initializes fields and stores the number of pthread destructor iterations. The thread itself calls `Init()` after start, which discovers stack/TLS ranges and clears their shadows. On thread exit, `DFsanTSDDtor()` may re-register the TSD value until the final destructor iteration, then clears the current-thread pointer with a signal fence and destroys the thread. Destruction commits allocator cache state, clears stack/TLS shadow again for later destructors, unmaps the thread object, and destroys dynamic TLS bookkeeping.

## Dependencies
- Includes `dfsan_thread.h`, `dfsan.h`, and sanitizer_common TLS helpers.
- Uses pthread TSD APIs.
- Uses sanitizer_common `GetThreadStackAndTls`, `DTLS_Get`, `ForEachDVT`, `DTLS_Destroy`, and destructor iteration helpers.

## Integration Points
- `dfsan.cpp` initializes TSD and creates the main thread during runtime startup.
- `dfsan_custom.cpp` creates `DFsanThread` objects in `pthread_create` wrappers and uses signal-handler enter/leave state.
- `dfsan_allocator.cpp` retrieves per-thread malloc storage through `GetCurrentThread()`.
- Stack unwinding in `dfsan.cpp` uses thread stack bounds for fast unwinds.

## Risks
- `SetCurrentThread()` asserts that the current thread pointer is not already set; reuse or nested initialization would fail.
- Clearing TLS and stack labels is essential to avoid stale taint in runtime-provided memory.
- Destructor iteration logic must align with pthread implementation behavior so DFSan state outlives later TSD destructors but is eventually unmapped.
- Signal handlers can observe current-thread state, so teardown uses an atomic signal fence after nulling the pointer.

## Test/Build Signals
- Thread tests should cover main thread initialization, pthread start/join, allocator cache commit on exit, and signal handling during teardown.
- Dynamic TLS tests exercise `ForEachDVT` and `DTLS_Destroy()` paths.
