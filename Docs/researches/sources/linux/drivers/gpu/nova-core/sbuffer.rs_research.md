# Research: sources/linux/drivers/gpu/nova-core/sbuffer.rs

## Purpose

This file implements `SBufferIter`, a small stream abstraction over multiple discontiguous byte slices. It lets Nova read from or write to fragmented buffers without first requiring a contiguous allocation.

## Important APIs/Data Structures

- `SBufferIter<I>` stores a current slice and an iterator of remaining slices.
- `new_reader()` creates an iterator over immutable `&[u8]` slices.
- `new_writer()` creates an iterator over mutable `&mut [u8]` slices.
- `read_exact()` mimics `std::io::Read::read_exact()` for readers.
- `flush_into_kvec()` copies all remaining reader bytes into a `KVec<u8>`.
- `write_all()` mimics `std::io::Write::write_all()` for writers.
- The reader variant implements `Iterator<Item = u8>`.

## Control Flow

- Construction skips empty slices and sets `cur_slice` to the first non-empty slice.
- `get_slice_internal()` either returns the whole current slice and advances, or splits the current slice and saves the remainder.
- Reader methods repeatedly request slices until the destination is filled or the buffer ends.
- Writer methods repeatedly request mutable slices until the source is consumed or the buffer runs out.
- `flush_into_kvec()` drains the current and remaining slices into a kernel vector.

## Dependencies

- `core::ops::Deref` abstracts over immutable and mutable slices for shared traversal logic.
- Kernel allocation flags and `KVec` are used by `flush_into_kvec()`.
- Kernel error codes `EINVAL` and `ETOOSMALL` signal short reads and writes.

## Integration Points

- GSP message handling uses `SBufferIter` to read command or RPC payloads split across message buffers.
- Any Nova path with scatter/gather-like byte fragments can use it to avoid local ad hoc slice walking.
- Writer mode can populate multi-slice transport buffers with a single call.

## Risks

- `read_exact()` returns `EINVAL` while `write_all()` returns `ETOOSMALL`; callers need to interpret the asymmetric errors correctly.
- `flush_into_kvec()` allocates and copies all remaining bytes, so large or untrusted buffers can trigger allocation pressure.
- The iterator consumes state; accidental reuse after a read/write may observe only remaining bytes.

## Test/Build Signals

- Compile-time type bounds distinguish reader and writer APIs.
- Focused unit tests should cover empty slices, split boundaries, exact fits, short reads, short writes, and iterator byte order.
- GSP sequencer message parsing is an integration signal for reader-side draining.
