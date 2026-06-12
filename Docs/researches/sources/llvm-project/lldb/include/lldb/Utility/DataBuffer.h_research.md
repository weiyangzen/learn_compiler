# Research: sources/llvm-project/lldb/include/lldb/Utility/DataBuffer.h

## Purpose

`DataBuffer.h` declares abstract read-only and writable byte-buffer interfaces used to share raw data across LLDB components.

## Important APIs and Data Structures

- `DataBuffer` requires `GetByteSize()` and protected `GetBytesImpl()`.
- `GetBytes()` and `GetData()` expose const byte access.
- `WritableDataBuffer` adds mutable `GetBytes()` and mutable `GetData()`.
- `DataBufferUnowned` wraps caller-owned mutable bytes with a size.
- Classes provide LLVM-style RTTI through `ID`, `isA()`, and `classof()`.

## Control Flow

Subclasses provide storage and byte-size implementations. Consumers use shared pointers to `DataBuffer` and can access array refs without knowing whether the data comes from heap storage, memory mapping, or unowned memory.

## Dependencies

The header depends on LLDB offset types, fixed-width integers, C string headers, and LLVM `ArrayRef`/`MutableArrayRef`.

## Integration Points

`DataExtractor`, trace binary-data paths, object-file readers, and encoders use data buffers to share byte ranges and storage implementations.

## Risks

`DataBufferUnowned` does not own its bytes, so the caller must guarantee lifetime. Mutable access through `WritableDataBuffer` must not be exposed for read-only storage. `GetData()` assumes `GetBytes()` remains valid for the returned range.

## Test/Build Signals

Signals include correct byte sizes, null/empty data handling, RTTI class checks, mutable writes through writable buffers, and no lifetime issues for unowned wrappers in controlled tests.
