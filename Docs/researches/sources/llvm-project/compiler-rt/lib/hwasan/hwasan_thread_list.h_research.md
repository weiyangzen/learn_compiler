# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_thread_list.h

## Purpose

`hwasan_thread_list.h` defines `HwasanThreadList`, the live-thread registry and storage allocator for HWASan `Thread` objects and stack allocation history ring buffers. It also documents the ABI-sensitive memory layout used by compiler instrumentation.

## Important APIs and Data Structures

Important structures are `ThreadStats` and `HwasanThreadList`. Key methods include `CreateCurrentThread`, `ReleaseThread`, `DontNeedThread`, `RemoveThreadFromLiveList`, `GetThreadByBufferAddress`, `MemoryUsedPerThread`, `VisitAllLiveThreads`, `FindThreadLocked`, stats methods, `GetRingBufferSize`, and explicit `Lock`/`Unlock`. `RingBufferSize()` maps `flags()->stack_history_size` to a supported power-of-two page multiple.

## Control Flow

Thread creation reuses a zeroed free-list entry or allocates from the pre-reserved storage region, adds it to the live list, initializes the thread with ring-buffer memory immediately before the `Thread` object, and updates stats. Release removes stats and live-list membership, destroys the thread, releases pages to the OS, then pushes the object to the free list.

## Dependencies

The header depends on HWASan flags, allocator, thread definitions, sanitizer synchronization primitives, mmap vectors, page release helpers, and `ThreadArgRetval`.

## Integration Points

Compiler-generated instrumentation relies on the documented ring-buffer and shadow-adjacent layout. HWASan startup calls `InitThreadList`, thread lifecycle code uses the registry, and LSan locks or scans the live list.

## Risks

The ring-buffer alignment and encoded thread-local word layout are ABI contracts. Increasing ring-buffer shifts or changing placement can break already-compiled code, especially Android code noted in the comments. Lock ordering also matters for LSan integration.

## Test/Build Signals

Signals include clean HWASan thread creation under varied `stack_history_size`, no storage overflow checks, correct live-thread stats, valid `GetThreadByBufferAddress` decoding, and leak scans that require locked live-list traversal.
