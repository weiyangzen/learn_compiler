# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_thread.h

## Purpose
`dfsan_thread.h` declares the per-thread DFSan runtime object. It exposes thread stack/TLS bounds, signal-handler state, allocator storage, start-routine state, and TSD lifecycle hooks.

## Important APIs/Data Structures
- `class DFsanThread` stores start routine, argument, origin-tracking flag, stack bounds, TLS bounds, signal-handler nesting count, destructor iterations, starting signal set, and `DFsanThreadLocalMallocStorage`.
- Public lifecycle methods include `Create()`, `Init()`, `ThreadStart()`, `Destroy()`, and static `TSDDtor()`.
- Accessors expose stack top/bottom, TLS begin/end, `IsMainThread()`, signal-handler state, and malloc storage.
- Free functions `GetCurrentThread()`, `SetCurrentThread()`, `DFsanTSDInit()`, and `DFsanTSDDtor()` manage current-thread storage and pthread-specific destructor wiring.

## Control Flow
The header defines the thread object's contract; implementation is in `dfsan_thread.cpp`. A DFSan-managed thread is allocated by `Create()`, installed as current with `SetCurrentThread()`, initialized by `Init()`, used to run the user callback through `ThreadStart()`, and destroyed by pthread TSD destructor flow.

## Dependencies
- Includes `dfsan_allocator.h` for per-thread malloc storage.
- Includes sanitizer_common common and POSIX headers for types such as `thread_callback_t`, `thread_return_t`, and `__sanitizer_sigset_t`.
- Used by `dfsan.cpp`, `dfsan_allocator.cpp`, `dfsan_custom.cpp`, and `dfsan_interceptors.cpp`.

## Integration Points
- `InSignalHandler()` is consulted by origin chaining and callback dispatch to avoid unsafe work in signal handlers.
- Stack bounds are used by sanitizer_common stack unwinding.
- TLS bounds are used by TLS interceptors and stack/TLS shadow clearing.
- Malloc storage is used as the per-thread allocator cache.

## Risks
- The comment states there is no constructor and objects must be valid when zero-initialized; adding non-trivial members could break mmap allocation.
- `track_origins_` is stored but not exposed in this header, so any future use must maintain initialization from pthread wrappers.
- Signal-handler nesting is an unsigned counter; enter/leave calls must stay balanced.

## Test/Build Signals
- Build catches missing sanitizer_common thread type definitions.
- Runtime thread, signal, allocator, and origin tests validate this class indirectly through current-thread behavior.
