# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_thread.h

## Purpose
Declares MemProf private thread abstractions used by runtime code to represent live threads, preserve thread contexts by tid, expose stack/TLS bounds, and provide current-thread accessors.

## Important APIs/Data Structures
`MemprofThreadContext` derives from `ThreadContextBase` and carries `announced`, `destructor_iterations`, and `MemprofThread *thread`. `MemprofThread` exposes creation/destruction, initialization, `ThreadStart`, stack/TLS accessors, `AddrIsInStack`, unwinding state, `MemprofThreadLocalMallocStorage`, and `MemprofStats`. Free functions expose `memprofThreadRegistry`, `GetThreadContextByTidLocked`, `GetCurrentThread`, `SetCurrentThread`, `GetCurrentTidOrInvalid`, and `EnsureMainThreadIDIsCorrect`.

## Control Flow
The header establishes that `MemprofThread` has no constructor and must be valid when mmap-zeroed. Runtime code allocates it through `Create`, sets context from `MemprofThreadContext::OnCreated`, initializes stack/TLS from the running thread, and later destroys it through the TSD destructor path.

## Dependencies
Includes MemProf allocator, internal definitions, stats, sanitizer common utilities, sanitizer libc, and `sanitizer_thread_registry`. It forward declares `__sanitizer::DTLS` for dynamic TLS tracking.

## Integration Points
Allocator code uses `malloc_storage()`, reporting/accounting uses `stats()`, stack unwinding uses stack bounds and `isUnwinding`, and registry-based lookup uses `ThreadContextBase` semantics. Fork handling depends on the exported main-thread OS-id correction function.

## Risks
The object layout is constrained by mmap-zero initialization; adding fields that require constructors would be unsafe. `MemprofThreadContext` size is capped at 256 bytes. TSD and registry invariants require one current thread per OS thread and no premature context reuse.

## Test/Build Signals
Compile-time signal includes `COMPILER_CHECK(sizeof(MemprofThreadContext) <= 256)`. Runtime validation is primarily via checks in `memprof_thread.cpp` and users of the header.
