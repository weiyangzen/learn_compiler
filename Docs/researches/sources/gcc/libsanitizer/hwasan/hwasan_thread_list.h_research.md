# Research: sources/gcc/libsanitizer/hwasan/hwasan_thread_list.h

## Purpose
Defines the HWASan live-thread registry and thread-object allocator. It also documents the ABI-critical memory layout constraints that let compiler instrumentation update stack history ring buffers and recover the shadow base with minimal instructions.

## Important APIs/data structures
`RingBufferSize()` derives the per-thread stack history buffer size from `flags()->stack_history_size`. `ThreadStats` tracks live thread count and total stack size. `HwasanThreadList` manages free-space allocation, a free list, a live list, and aggregate stats, all protected by `SpinMutex` instances. Important methods include `CreateCurrentThread`, `ReleaseThread`, `GetThreadByBufferAddress`, `VisitAllLiveThreads`, `FindThreadLocked`, `GetThreadStats`, and the explicit `Lock`/`Unlock` helpers used by LSan.

## Control flow
Construction computes `ring_buffer_size_` and `thread_alloc_size_` so each allocation contains a ring buffer followed by a `Thread`. Thread creation first tries to recycle an entry from `free_list_`, otherwise allocates from the monotonic storage region. It zeroes recycled storage, pushes the thread into the live list, calls `Thread::Init`, and updates stats. Release removes stats and live-list membership, destroys thread state, releases pages back to the OS, and pushes the entry into the free list for reuse.

## Dependencies
Depends on core HWASan headers, runtime flags, allocator support, and sanitizer thread-argument/return-value helpers. It relies on `CompactRingBuffer` ABI assumptions from sanitizer-common and on page-release helpers from sanitizer runtime support.

## Integration points
This class is the central registry consulted by `hwasan_report.cpp`, `hwasan_thread.cpp`, and LSan bridge code. The documented packing of ring-buffer size metadata into a thread-local word is part of the compiler/runtime contract and therefore an integration point with LLVM instrumentation, not just runtime code.

## Risks
The memory-layout comments are effectively ABI documentation; changing them without compiler changes will break instrumentation. The storage allocator is monotonic and `CHECK_LE`s against the region end, so under-sizing the reserved memory becomes a hard startup/runtime failure. Lock ordering also matters because LSan and reporting code visit live threads under these mutexes.

## Test/build signals
`RingBufferSize()` has an explicit hard limit with a `CHECK(0)` fallback, signaling that oversized stack-history settings are unsupported. The header contains most of the implementation inline, so compile success across users of the class is a meaningful build signal. Runtime stats and thread-list traversal are primary behavioral probes.
