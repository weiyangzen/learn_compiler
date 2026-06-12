# Research: sources/llvm-project/compiler-rt/lib/asan/asan_thread.cpp

## Purpose
`asan_thread.cpp` implements ASan thread lifecycle tracking, current-thread storage, stack/TLS shadow cleanup, fake-stack management, fiber-switch support, and LSan thread-range integration.

## Important APIs/Data Structures
- `AsanThreadContext` links sanitizer common `ThreadContextBase` entries to live `AsanThread` objects.
- Global `ThreadRegistry` and `ThreadArgRetval` instances are lazily placement-constructed by `InitThreads()`.
- `AsanThread::Create()`, `Init()`, `ThreadStart()`, `Destroy()`, and `TSDDtor()` manage thread objects.
- Stack/fake-stack helpers include `GetStackFrameAccessByAddr()`, `GetStackVariableShadowStart()`, `AddrIsInStack()`, `SuppressFakeStack()`, and `UnsuppressFakeStack()`.
- Fiber interfaces are exposed as `__sanitizer_start_switch_fiber()` and `__sanitizer_finish_switch_fiber()`.

## Control Flow
Thread creation mmaps an `AsanThread`, copies start data, and registers it. Thread start initializes stack/TLS bounds, clears shadow for stack and TLS, optionally creates a fake stack, registers OS thread id, and installs an alternate signal stack. Destruction finishes the registry entry, commits allocator cache stats, unsets signal stack, flushes stats, clears stack/TLS shadow, deletes fake stack, unmaps the thread object, and destroys dynamic TLS. Fiber switching records next stack bounds, detaches or restores fake stacks, and updates active stack bounds at finish.

## Dependencies
The file depends on ASan allocator, interceptors, mapping, poisoning, stack, fake stack, stats, LSan common hooks, StackDepot, thread registry/history, TLS helpers, and sanitizer placement new/common utilities.

## Integration Points
- Platform TSD implementations in POSIX/Windows files call `AsanThread::TSDDtor()` and store `AsanThreadContext`.
- `asan_rtl.cpp` creates the main thread during initialization.
- Reporting code locks the thread registry and uses stack lookup to describe addresses and current threads.
- LSan calls exported thread-range helpers to enumerate stacks, TLS, fake stacks, thread ids, and extra thread-context pointers.

## Risks
- `AsanThreadContext` objects are intentionally never freed; registry reuse would be unsafe with TSD destructor timing.
- Stack switching uses atomic state and must handle current versus next stack bounds during a transition.
- Fake-stack lazy initialization is async-signal-safe but has pointer sentinel states `0`, `1`, and real pointer.
- Clearing stack/TLS shadow during destruction prevents false positives in late destructors but can hide bugs after thread teardown starts.

## Test/Build Signals
- Tests should cover thread creation/destruction, current-thread lookup, fake-stack use-after-return, stack address descriptions, fiber switch APIs, and late TSD destructors.
- LSan integration tests should verify thread stack/TLS/fake-stack enumeration under locked registry conditions.
- Platform builds should include Fuchsia exclusions and POSIX/Windows TSD implementations.
