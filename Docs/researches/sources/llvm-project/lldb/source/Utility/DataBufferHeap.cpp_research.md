# Research: sources/llvm-project/lldb/source/Utility/DataBufferHeap.cpp

## Purpose
`DataBufferHeap.cpp` implements a heap-owned writable data buffer for LLDB utility code. It provides byte storage that can be copied, resized, appended, and exposed through the common `DataBuffer` interface.

## Important APIs/data structures
The main type is `DataBufferHeap`, backed by `m_data` byte storage. Key APIs include default, sized, source-copy, and `DataBuffer` copy constructors; `GetBytesImpl`; `GetByteSize`; `SetByteSize`; `CopyData`; `AppendData`; and `Clear`. This file also defines RTTI anchor IDs for `DataBuffer`, `WritableDataBuffer`, `DataBufferUnowned`, and `DataBufferHeap`.

## Control flow
Constructors initialize `m_data` empty, with repeated byte values, or by copying source bytes. `CopyData` replaces the buffer contents; `AppendData` extends it. `SetByteSize` resizes and returns the resulting size. `GetBytesImpl` returns `nullptr` for empty storage and a stable pointer for non-empty storage.

## Dependencies
The file depends on `DataBufferHeap.h` and the base buffer classes declared through Utility headers.

## Integration points
`DataBufferHeap` is used by `DataExtractor`, `DataEncoder`, object/debug data readers, and code that needs ownership of a byte range independent of the original source.

## Risks
All data is copied into heap storage, which is safe but can be expensive for large buffers. Callers must not retain raw byte pointers across resize/append operations because vector storage can move. Null source pointers with nonzero lengths must be avoided by callers.

## Test/build signals
`DataBufferHeap.cpp` is part of `lldbUtility`. Tests should cover empty buffers, resizing, copy/append correctness, pointer nullability for empty buffers, and interactions with `DataExtractor`.
