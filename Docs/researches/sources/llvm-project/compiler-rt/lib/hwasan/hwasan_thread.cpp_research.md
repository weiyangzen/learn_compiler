# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_thread.cpp

## Purpose

`hwasan_thread.cpp` implements HWAddressSanitizer per-thread runtime state: initialization, stack/TLS tagging, allocator cache lifecycle, stack-history buffers, random tag generation, fiber switching, and LSan thread-range integration.

## Important APIs and Data Structures

Important methods include `Thread::Init`, `InitStackRingBuffer`, `InitStackAndTls`, `Destroy`, `StartSwitchFiber`, `FinishSwitchFiber`, `stack_top`, `stack_bottom`, `stack_size`, and `GenerateRandomTag`. The file also provides `EnsureMainThreadIDIsCorrect`, LSan bridge functions such as `LockThreads` and `GetThreadRangesLocked`, and the public fiber switch interfaces `__sanitizer_start_switch_fiber` and `__sanitizer_finish_switch_fiber`.

## Control Flow

Thread creation assigns a unique id, records OS thread id for non-main threads, optionally allocates heap-history storage, initializes the stack ring buffer, discovers stack/TLS, initializes dynamic TLS and allocator cache, prints verbose diagnostics, and clears tags for stack/TLS ranges. Destruction reverses allocator and TLS state, clears shadow, deletes heap history, and unregisters the current-thread pointer. Fiber switching records pending stack bounds, then atomically commits them on finish.

## Dependencies

The file depends on HWASan flags, mapping, poisoning, allocator, thread list, sanitizer atomics, random/time helpers, TSD setup, placement new, and dynamic TLS helpers.

## Integration Points

It is called by the HWASan thread list when creating or releasing threads. Allocator code consults thread-local caches and tagging state. LSan uses the exported locked thread-range helpers to scan stacks, TLS, and argument/return-value records.

## Risks

The current-thread pointer must be established before instrumented code or tagged allocation runs. Stack-switch atomics guard fiber transitions, but misuse causes fatal reports. Random tag generation must avoid zero tags unless tagging is disabled. Clearing stack/TLS shadow uses pointer tags and must match mapping rules.

## Test/Build Signals

Signals include successful HWASan runtime builds, clean thread create/destroy cycles with `verbose_threads`, correct fiber switching through sanitizer interfaces, stable LSan leak scans, and no false stack/TLS tag mismatches during thread startup or teardown.
