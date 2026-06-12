# Research: sources/llvm-project/compiler-rt/lib/xray/xray_buffer_queue.cpp

## Purpose

`xray_buffer_queue.cpp` implements `BufferQueue`, the fixed-size circular buffer pool used by XRay FDR logging and profiling to hand out preallocated tracing buffers without allocating on hot instrumentation paths.

## Important APIs and Data Structures

The file defines allocation helpers for `BufferQueue::ControlBlock`, reference-count helpers, padded per-buffer extents storage, and the concrete implementations of `init()`, `getBuffer()`, `releaseBuffer()`, `finalize()`, `cleanupBuffers()`, and the destructor. `ExtentsPadded` keeps each `atomic_uint64_t` extents counter on its own cache line.

## Control Flow

`init()` requires a finalized queue, cleans old buffers, allocates backing storage and extents storage, initializes `BufferRep` entries, advances the generation, and clears `Finalizing`. `getBuffer()` rejects finalizing queues, advances the circular `Next` pointer under the spin mutex, increments backing-store references, and returns a generation-stamped buffer. `releaseBuffer()` validates the generation and address range, advances `First`, preserves the buffer as used data, decrements references, copies the final extents, and clears the caller's `Buffer`. `finalize()` atomically flips the finalizing latch.

## Dependencies

It depends on sanitizer atomics, spin mutexes, libc helpers, scope-exit cleanup, `xray_allocator.h`, and `xray_defs.h`. Non-Fuchsia builds also include sanitizer POSIX support, and the implementation uses `sys/mman.h`.

## Integration Points

FDR logging uses queue buffers as per-thread record storage. Profiling uses the same queue as arena backing for trie nodes, roots, stacks, and collected thread data. Iterators over used buffers feed flushing and buffer-processing APIs.

## Risks

Correctness relies on reference counts outliving released or stale-generation buffers. The address check uses raw range comparisons against current backing storage, so generation transitions must be respected. `cleanupBuffers()` assumes `Buffers` and `BufferCount` describe the current array. Extents false sharing is explicitly avoided; changing padding could harm hot-path scalability.

## Test and Build Signals

Relevant signals are XRay unit tests for buffer queues, FDR/profiling tests that exhaust and recycle buffers, sanitizer builds on Fuchsia and POSIX paths, and stress tests covering finalize/reinit while threads still hold old-generation buffers.
