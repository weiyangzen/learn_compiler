# Research: sources/llvm-project/lldb/source/Utility/DataEncoder.cpp

## Purpose
`DataEncoder.cpp` implements byte serialization helpers for writing integers, addresses, strings, and raw bytes into a mutable buffer with a selected byte order and address size.

## Important APIs/data structures
The main type is `DataEncoder`, backed by a writable `DataBufferHeap` shared pointer. Key APIs include constructors, `GetData`, `GetByteSize`, `PutU8`, `PutU16`, `PutU32`, `PutU64`, `PutUnsigned`, `PutAddress`, `PutData`, `PutCString`, and append variants such as `AppendU8`, `AppendU16`, `AppendAddress`, `AppendData`, and `AppendCString`.

## Control flow
`Put*` methods check whether the target offset plus width fits in the current buffer, encode according to `m_byte_order`, and return the next offset or the original/failure offset. `PutUnsigned` dispatches by byte size, while `PutAddress` uses `m_addr_size`. Append methods grow the underlying `DataBufferHeap` first, then call the matching `Put*` method at the old end.

## Dependencies
The file depends on `DataEncoder.h`, `DataBufferHeap.h`, `Endian.h`, LLVM endian helpers, and LLVM error handling.

## Integration points
`DataEncoder` is the write-side counterpart to `DataExtractor`. It is useful for constructing packets, serialized debug records, target memory blobs, or test fixtures with explicit endian behavior.

## Risks
Unsupported byte sizes call fatal/error paths, so callers must validate widths. Offset-based writes fail if the buffer has not been sized enough. Address encoding depends entirely on a correct `m_addr_size`.

## Test/build signals
`DataEncoder.cpp` is part of `lldbUtility`. Tests should round-trip with `DataExtractor` for little/big endian values, boundary offsets, address sizes from 1 to 8, string null termination, and append growth.
