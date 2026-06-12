# Research: sources/llvm-project/lldb/source/Utility/ZipFile.cpp

## Purpose
Implements minimal ZIP central-directory lookup for uncompressed files in a memory buffer. It finds a file path and returns its data offset and size without full archive extraction.

## Important APIs/Data Structures
Internal packed-layout structs model the end-of-central-directory record, central-directory record, and local-file header using LLVM unaligned endian integer types. Public API is `ZipFile::Find(DataBufferSP zip_data, StringRef file_path, offset_t &file_offset, offset_t &file_size)`.

## Control Flow
`Find` locates the EOCD record by scanning backward from the end within the maximum comment-size window, validates central directory bounds, iterates central-directory records, compares file names, validates the local header, rejects compressed entries, and returns the raw file data span.

## Dependencies
Depends on `ZipFile.h`, `DataBuffer`, `FileSpec`, LLVM endian support, and byte-wise `memcmp`.

## Integration Points
Any LLDB component needing direct access to stored entries inside a ZIP-like buffer can use this as a lightweight lookup helper.

## Risks
ZIP64, compression, multi-disk archives, and data descriptors are not supported. Pointer arithmetic assumes the buffer is large enough for candidate headers; malformed tiny buffers need test coverage. Only exact path matches are found.

## Test/Build Signals
Tests should cover valid uncompressed entries, missing EOCD, comments near the search limit, invalid signatures, compressed entries, central-directory bounds failures, empty file names, missing file paths, and malformed local-header offsets.
