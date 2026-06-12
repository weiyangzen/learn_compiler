# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_thread.cpp

## Purpose
Implements MemProf runtime thread lifecycle support: creating `MemprofThread` records, registering them with sanitizer_common `ThreadRegistry`, binding current-thread state through TSD, discovering stack/TLS ranges, and cleaning up per-thread allocator/stat state on thread exit.

## Important APIs/Data Structures
Key APIs are `MemprofThread::Create`, `ThreadStart`, `Init`, `Destroy`, `TSDDtor`, `CreateMainThread`, `GetCurrentThread`, `SetCurrentThread`, `GetCurrentTidOrInvalid`, and `EnsureMainThreadIDIsCorrect`. `MemprofThreadContext` is a `ThreadContextBase` subclass that stores a back pointer to the live `MemprofThread`. `memprofThreadRegistry()` lazily constructs a process-global `ThreadRegistry` in static storage.

## Control Flow
`Create` mmaps a zeroed `MemprofThread`, stores the user start routine and argument, and creates a registry entry. `ThreadStart` initializes stack/TLS metadata, marks the registry thread as started, optionally signals registration completion, then invokes the user start routine. The main thread is created with no start routine and bound immediately. On TSD destruction, `TSDDtor` calls `Destroy`, which commits thread-local malloc storage, finishes the registry thread, flushes stats, unmaps the thread object, and destroys dynamic TLS state.

## Dependencies
Depends on MemProf allocator, interceptors, mapping, stack, and stats helpers plus sanitizer_common thread registry, low-level allocator, stack depot, TSD, stack/TLS, mmap, mutex, and dynamic TLS utilities.

## Integration Points
Thread registration supplies IDs and parent/creation stack information used by interceptors and allocator accounting. `SetCurrentThread` makes TSD the runtime lookup path for allocation and reporting code. `EnsureMainThreadIDIsCorrect` supports fork handling by updating main-thread OS id.

## Risks
Thread contexts are intentionally never reused because TSD destructors can run after logical thread finish. Misordered `SetCurrentThread` calls fail checks. Stack bounds must fall in MemProf application memory. Destroy order is sensitive because allocator caches and dynamic TLS must be handled before the thread object is unmapped.

## Test/Build Signals
No direct tests in this file. Build coverage comes from MemProf runtime compilation; behavioral coverage is likely through thread-aware MemProf tests and sanitizer_common TSD/thread-registry paths.
