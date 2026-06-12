# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/buffer.h

## Purpose

`buffer.h` implements a reusable circular file buffer abstraction for external I/O. It keeps a contiguous active frame while preserving surrounding bytes for tabbing and reducing system calls.

## Important APIs/Data Structures

- `LeftShiftBufferCircularly` rotates circular buffer contents.
- `FileFrame<STORE, minBuffer>` is a CRTP template that delegates `Read` and `Write` to `STORE`.
- Public APIs include `ReadFrame`, `WriteFrame`, `Flush`, `TruncateFrame`, `FrameAt`, `Frame`, `FrameLength`, and `BytesBufferedBeforeFrame`.
- Internal state tracks allocated `buffer_`, `size_`, `fileOffset_`, `start_`, `length_`, `frame_`, and `dirty_`.

## Control Flow

Reads flush dirty data, reallocate if needed, reset or move the frame to the requested file offset, force contiguity when the requested frame would wrap, and fill missing bytes from storage. Writes reallocate, flush or retain existing data as needed, mark the buffer dirty, and extend valid length. Flush writes dirty chunks and discards written bytes until only the requested keep region remains.

## Dependencies

It depends on `IoErrorHandler`, runtime memory allocation helpers, freestanding `memcpy`/`memmove`, algorithm utilities, and a `STORE` type implementing `Read` and `Write`.

## Integration Points

External file units can inherit or embed `FileFrame` to buffer raw file operations while supporting formatted positioning operations such as `T`, `TL`, and `TR` without always seeking the underlying file.

## Risks

Circular-buffer invariants are subtle: frame contiguity, dirty flushing, and file offsets must stay synchronized. Reallocation copies wrapped data and must avoid null-source undefined behavior. Large frame requests can cause substantial allocation growth.

## Test/Build Signals

Useful tests include reads and writes across wrap boundaries, tabbing backward within buffered data, partial EOF reads, flushing with kept suffix bytes, truncation, and pseudo-file builds requiring an extra NUL byte.
