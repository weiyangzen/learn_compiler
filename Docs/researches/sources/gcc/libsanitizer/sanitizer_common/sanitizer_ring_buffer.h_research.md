# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_ring_buffer.h

## Purpose
This header provides two lightweight fixed-size ring buffers for sanitizer runtimes: a conventional mmap-backed `RingBuffer<T>` and a space-efficient `CompactRingBuffer<T>` for constrained metadata layouts. Both prioritize push speed over generality.

## Important APIs/Data Structures
`RingBuffer<T>` offers `New`, `Delete`, `push`, `operator[]`, `size`, and size-in-bytes helpers. `CompactRingBuffer<T>` stores its entire state in one machine word by packing storage size and next-element pointer into `long_`, and exposes constructors, `push`, `operator[]`, and storage-boundary helpers.

## Control Flow
`RingBuffer<T>::push` writes to `next_`, decrements the pointer, and wraps when it reaches the metadata area. `CompactRingBuffer<T>::push` writes at `Next()`, increments, then masks the pointer back into the storage range; reads index backward from the next-slot marker.

## Dependencies
The file depends on sanitizer mmap and memory helpers, integer utilities such as `IsPowerOfTwo`, and compile-time checks on pointer and page sizes. `CompactRingBuffer` is only available on 64-bit sanitizer builds.

## Integration Points
These buffers are intended for sanitizer metadata where fixed capacity and wraparound history are acceptable, such as event logs or compact thread-local state. The compact form is explicitly motivated by external consumers that need tiny encoded state.

## Risks
Both templates assume POD-like element types and precise alignment/size invariants; violating them breaks the pointer arithmetic. `CompactRingBuffer` is especially brittle because it requires storage aligned to twice its size and encodes addresses in noncanonical truncated form before sign extension.

## Test/Build Signals
Compile-time checks enforce some invariants immediately. Runtime tests should stress wraparound, indexing order, external-storage alignment, and page-sized capacities, especially for the compact variant.
