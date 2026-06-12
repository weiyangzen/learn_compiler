# Research: sources/llvm-project/lldb/include/lldb/Utility/StreamBuffer.h

## Purpose
`StreamBuffer` is a fixed-small-buffer stream implementation backed by `llvm::SmallVector<char, N>`. It collects stream output in memory without heap allocation for small packets.

## Important APIs/Data Structures
`template <unsigned N> class StreamBuffer` derives from `Stream` and stores `llvm::SmallVector<char, N> m_packet`. It implements `Flush` as a no-op, `Clear`, `GetData`, `GetSize`, and `WriteImpl` that appends bytes into the vector.

## Control Flow
Callers write through normal `Stream` APIs. `WriteImpl` appends the requested bytes to `m_packet`, and `GetData`/`GetSize` expose the accumulated byte range. `Clear` resets the vector contents.

## Dependencies
The header depends on `Stream`, LLVM `SmallVector`, and standard cstdio/string headers.

## Integration Points
It is useful for packet construction, temporary formatted buffers, and APIs requiring a `Stream` interface but needing in-memory bytes. `StreamGDBRemote` uses a string-backed sibling for protocol text; `StreamBuffer` is better suited to vector-backed data.

## Risks
`GetData` is not guaranteed to be null-terminated unless callers explicitly write a null byte. Pointers returned from `GetData` can be invalidated by further writes. Large output can still allocate once the small-vector inline capacity is exceeded.

## Test/Build Signals
Tests should cover append behavior, clear, zero-length writes, inline capacity spillover, and null-termination expectations for C-string consumers.
