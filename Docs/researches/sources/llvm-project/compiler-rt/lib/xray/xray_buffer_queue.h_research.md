# Research: sources/llvm-project/compiler-rt/lib/xray/xray_buffer_queue.h

## Purpose

`xray_buffer_queue.h` declares `BufferQueue`, a preallocated circular queue of fixed-size buffers used by XRay modes that must avoid dynamic allocation in instrumented handlers.

## Important APIs and Data Structures

`ControlBlock` places a reference count on a cache-line-sized prefix before contiguous data. `Buffer` carries `Extents`, `Generation`, `Data`, `Size`, and private backing-store metadata. `BufferRep` pairs a `Buffer` with a `Used` marker. Public APIs include `getBuffer()`, `releaseBuffer()`, `init()`, `finalize()`, `finalizing()`, `generation()`, `ConfiguredBufferSize()`, `apply()`, and used-buffer iterators. `ErrorCode` exposes queue lifecycle and ownership failures.

## Control Flow

Consumers construct a queue with a buffer size and count, obtain buffers with `getBuffer()`, write into `Data` while updating `Extents`, and return buffers through `releaseBuffer()`. `finalize()` stops future acquisitions but permits releases. `init()` starts a new generation after finalization, allowing stale buffers to be detected. `apply()` locks the queue and visits only buffers marked `Used`.

## Dependencies

The header depends on sanitizer atomics, common definitions, spin mutexes, `xray_defs.h`, and standard size/integer types. The implementation expects `kCacheLineSize` from sanitizer common headers.

## Integration Points

FDR controllers store records into `BufferQueue::Buffer` instances, FDR flushing iterates used buffers, and profiling allocators are built over buffers acquired from this queue.

## Risks

The iterator only skips unused entries when advancing, so `Used` state must match queue semantics. Public `Buffer` copies retain private backing-store references, making release discipline important. Reinitialization relies on generation checks to avoid corrupting new backing storage with stale releases.

## Test and Build Signals

Signals include compile coverage for template iterators, unit tests for acquire/release/finalize behavior, tests for used-buffer iteration, and mode tests that reinitialize queues across multiple logging runs.
