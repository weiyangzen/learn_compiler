# Research: sources/gcc/libsanitizer/hwasan/hwasan_thread.h

## Purpose
Declares the core per-thread object used by the HWASan runtime to track stack bounds, TLS ranges, allocator state, allocation history ring buffers, and tag-generation policy.

## Important APIs/data structures
Defines `StackAllocationsRingBuffer` as a compact ring buffer of `uptr` records. `Thread` exposes lifecycle methods (`Init`, `InitStackAndTls`, `InitStackRingBuffer`, `Destroy`), stack/TLS queries, fiber-switch methods, allocator/history accessors, random tag generation, tagging suppression, and metadata accessors such as `unique_id()` and `os_id()`. `ScopedTaggingDisabler` is a small RAII helper that temporarily forces zero tags in the current thread.

## Control flow
The header describes a zero-initialized, mmap-allocated object with no constructor, which is a meaningful lifecycle constraint. Callers create a thread object through the thread list, then initialize stack/TLS state, optionally delay stack ring-buffer setup on platforms like Fuchsia, and eventually destroy the thread from the runtime shutdown path. Fiber switching uses paired start/finish calls, and stack queries internally route through `GetStackBounds()` to handle in-progress switches.

## Dependencies
Depends on `hwasan_allocator.h`, sanitizer-common core types, and `sanitizer_ring_buffer.h`. The class surface also assumes the existence of `DTLS`, thread-local storage helpers, and `ThreadListHead` friendship from the broader HWASan runtime.

## Integration points
This header is consumed by the thread list, error reporting, allocator integration, and fiber-switch public APIs. `GetCurrentThread()` and `GetCurrentThreadLongPtr()` are the bridge between low-level TLS state and the rest of the runtime. The stack and heap history buffers are later read by the reporter in `hwasan_report.cpp`.

## Risks
The zero-initialization requirement is easy to violate if object allocation changes. `DisableTagging`/`EnableTagging` rely on balanced use rather than a checked state machine. Stack bounds, TLS bounds, and current-thread storage are part of the runtime's hidden ABI and must stay coherent across all platforms.

## Test/build signals
The file contains no implementation assertions beyond API shape, so validation is indirect through compilation and runtime behavior. The presence of explicit comments about zero-init and self-thread-only initialization is a strong signal that lifecycle misuse is a real failure mode.
