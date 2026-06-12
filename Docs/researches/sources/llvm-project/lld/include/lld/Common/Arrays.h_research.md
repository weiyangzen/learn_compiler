# Research: sources/llvm-project/lld/include/lld/Common/Arrays.h

## Purpose
Provides a tiny shared array utility for chunking byte buffers.

## Important APIs/Data Structures
`split(ArrayRef<uint8_t>, size_t)` returns a `std::vector<ArrayRef<uint8_t>>` of contiguous chunks, preserving a final short chunk.

## Control Flow
The function repeatedly takes `chunkSize` bytes from the front until the remainder fits, then appends any non-empty remainder.

## Dependencies
Depends on LLVM `ArrayRef` and C++ `vector`.

## Integration Points
Used by code such as Mach-O UUID hashing to parallelize large output-buffer processing.

## Risks
A zero `chunkSize` would not make progress, so callers must pass a positive size. Returned ArrayRefs borrow the original buffer and must not outlive it.

## Test/Build Signals
Header-only compilation validates syntax; output hashing or chunk-processing tests indirectly validate expected chunk boundaries.
