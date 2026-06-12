# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_ring_buffer.h

## Purpose
Provides fixed-size ring buffers for sanitizer runtime data, including a compact 64-bit-state variant used where object size is constrained.

## Important APIs/Data Structures
- `RingBuffer<T>` allocates its own mmap-backed storage and stores `last_`, `next_`, and flexible data.
- `CompactRingBuffer<T>` stores next pointer and storage size in one `uptr` on 64-bit targets.
- APIs include `New`, `Delete`, `size`, `SizeInBytes`, `push`, `operator[]`, and compact buffer copy construction.

## Control Flow
`RingBuffer::push` writes to `next_`, decrements, and wraps to `last_` when it reaches metadata. Indexing maps logical recent order to physical storage. `CompactRingBuffer` initializes from aligned external storage, pushes forward, wraps with bit arithmetic, and indexes relative to the encoded next pointer.

## Dependencies
Depends on sanitizer mmap/unmap, `CHECK`, power-of-two/alignment helpers, and word-size macros.

## Integration Points
Used by runtime components that need recent-event history without allocator churn, notably HWASan-style thread metadata as referenced by comments.

## Risks
Both variants assume POD-like `T`; `RingBuffer` requires `sizeof(T)` divisible by pointer size. `CompactRingBuffer` has strict size, page alignment, and address-sign-extension constraints. The compact wrap expression is delicate and architecture-dependent.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Unit tests should push past capacity, verify newest-to-oldest indexing, validate external-storage constraints, and cover copy construction for compact buffers.
