# Research: sources/llvm-project/libc/src/__support/threads/fork_callbacks.cpp

## Purpose
Stores and invokes callbacks registered for fork prepare, parent, and child phases.

## Important APIs/Data Structures
`ForkCallbackTriple` stores three callback pointers. `AtForkCallbackManager` owns a fixed-size callback array protected by `Mutex`, and exposes registration plus phase-specific invocation methods.

## Control Flow
Registration appends a callback triple while holding the manager mutex. Prepare callbacks are invoked in reverse registration order, while parent and child callbacks are invoked in registration order.

## Dependencies
Depends on `fork_callbacks.h`, libc lock guard, config macros, `Mutex`, and `size_t`.

## Integration Points
Backs libc `pthread_atfork`-style registration and internal fork lifecycle handling.

## Risks
Capacity is fixed at 1024 triples; registration fails after that. Callback execution while interacting with fork-sensitive locks is inherently delicate and order must match expected pthread semantics.

## Test/Build Signals
Tests should verify callback order, null callback handling if allowed by callers, registration capacity behavior, and invocation across prepare/parent/child fork paths.
