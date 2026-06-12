# Research: sources/llvm-project/lldb/source/Host/common/LZMA.cpp

## Purpose
`LZMA.cpp` implements optional xz/LZMA decompression helpers for LLDB. It reports availability at build time, extracts uncompressed size from xz metadata, and decompresses an input buffer into an LLVM small vector when LZMA support is enabled.

## Important APIs and Data Structures
The namespace is `lldb_private::lzma`. Public functions are `isAvailable`, `getUncompressedSize`, and `uncompress`. With LZMA enabled, helper `convertLZMACodeToString` maps `lzma_ret` codes to diagnostics.

## Control Flow
When `LLDB_ENABLE_LZMA` is false, `isAvailable` returns false and the other functions call `llvm_unreachable`. When enabled, `getUncompressedSize` validates the buffer is at least an xz stream footer, decodes the footer, validates the backward index size, decodes the xz index with unlimited memory limit, reads the uncompressed size, and frees the index. `uncompress` first gets the expected size, resizes the output buffer, then calls `lzma_stream_buffer_decode`.

## Dependencies
The file depends on `lldb/Host/Config.h`, LLVM `ArrayRef`, `SmallVectorImpl`, and `Error`, and the system `liblzma` header when enabled.

## Integration Points
LLDB components that may consume compressed debug or auxiliary data can query `lzma::isAvailable` and use these helpers to expand xz-compressed blobs in memory.

## Risks
Callers must not call decompression functions when `isAvailable` is false. The implementation trusts the xz index size enough to allocate the full uncompressed output, so malformed or huge inputs can lead to large allocations if metadata is accepted by liblzma. The memory limit is `UINT64_MAX`, deliberately avoiding protection from large decode memory requirements.

## Test/Build Signals
Build signal is `LLDB_ENABLE_LZMA` and liblzma availability. Tests should cover disabled availability, valid xz decompression, truncated header/footer, corrupt footer, corrupt index, wrong data stream, and large-size metadata handling.
