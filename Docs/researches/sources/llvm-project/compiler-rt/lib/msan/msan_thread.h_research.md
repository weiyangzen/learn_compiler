# Research: sources/llvm-project/compiler-rt/lib/msan/msan_thread.h

## Purpose
Declares the MSan per-thread runtime object and current-thread accessors.

## Important APIs/Data Structures
`class MsanThread` declares creation/destruction, initialization, `ThreadStart`, stack/TLS accessors, stack membership checks, signal-handler depth tracking, fiber switching, thread-local malloc storage, `destructor_iterations_`, and `starting_sigset_`. Private `StackBounds` tracks current and next stacks.

## Control Flow
The header specifies that `Init` must be called from the thread itself and that the object has no constructor because it is mmap-allocated and zero-initialized. Signal handling increments/decrements a depth counter, and fiber switching moves between stored stack bounds.

## Dependencies
Includes MSan allocator storage and sanitizer common/POSIX definitions for callbacks and signal sets.

## Integration Points
Used by interceptors for pthread creation, signal wrapping, allocator cache access, and fiber APIs. Platform TSD code exposes `GetCurrentThread` and `SetCurrentThread` declarations for runtime-wide current-thread lookup.

## Risks
Fields must remain zero-initialization-safe. Public mutable fields `destructor_iterations_` and `starting_sigset_` are coupled to platform TSD and pthread creation logic. Stack bounds must stay accurate for fast unwinding and stack poisoning.

## Test/Build Signals
Compile coverage comes from thread, platform, interceptors, allocator, and core runtime files. Runtime signal comes from threaded allocation/reporting, signal, and fiber tests.
