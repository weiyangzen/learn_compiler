# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_thread.h

## Purpose

`hwasan_thread.h` declares the HWASan `Thread` object and related helpers used to store per-thread sanitizer state. It is the shared contract between thread creation, allocator caching, stack history, TLS tracking, fiber switching, and tag generation.

## Important APIs and Data Structures

The main data structure is `__hwasan::Thread`, which intentionally has no constructor because instances are mmap-backed and must be valid when zero-initialized. It stores stack/TLS bounds, next stack bounds for fiber switching, `DTLS`, random tag state, allocator cache, heap and stack allocation ring buffers, unique and OS ids, tagging disable depth, and announcement state. It also defines `StackAllocationsRingBuffer`, `GetCurrentThread`, `GetCurrentThreadLongPtr`, `EnsureMainThreadIDIsCorrect`, and `ScopedTaggingDisabler`.

## Control Flow

Users call `Init`, optionally initialize stack/TLS with `InitStackAndTls`, and call `Destroy` at thread exit. Stack accessors route through `GetStackBounds`, which accounts for an in-progress fiber switch. Allocation code asks for the allocator cache and history buffers, while instrumentation can use generated tags and stack bounds.

## Dependencies

The header depends on HWASan allocator types, sanitizer common definitions, ring buffers, atomics, and dynamic TLS declarations provided by included sanitizer headers.

## Integration Points

`HwasanThreadList` allocates and recycles `Thread` objects. HWASan allocation, poisoning, interceptor, and LSan bridge code consume its accessors. The public fiber-switch sanitizer interfaces delegate to this class.

## Risks

Field order and zero-initialized validity are important because objects are manually allocated. Tagging disable depth must remain balanced. Stack bounds must remain coherent during fibers or leak scanning and error reporting can use stale ranges.

## Test/Build Signals

Build signals are clean inclusion from HWASan runtime sources. Runtime signals include valid thread ids, allocator cache ranges, stack/TLS scanning, random nonzero tags, and correct behavior when `ScopedTaggingDisabler` is used during low-level initialization.
