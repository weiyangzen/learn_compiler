# Research: sources/llvm-project/lldb/source/API/SBData.cpp

## Purpose
`SBData.cpp` implements the public byte-buffer/data-extractor API. It lets clients read typed values from raw bytes and create `SBData` instances from C strings and numeric arrays.

## Important APIs/Data Structures
The class wraps a shared `DataExtractorSP`. It exposes byte order, address byte size, byte size, typed readers for floats, integers, addresses, strings, raw-data reads, descriptions, `SetData`, `SetDataWithOwnership`, `Append`, and factory/setter helpers for C strings and integer/double arrays.

## Control Flow
Typed readers check for a valid extractor, pass a mutable offset to `DataExtractor`, and set `SBError` if the offset did not advance. Factory helpers allocate `DataBufferHeap`, set endian/address-size metadata, and return an `SBData` wrapping the extractor.

## Dependencies
Dependencies include `DataExtractor`, `DataBufferHeap`, `DumpDataExtractor`, `SBError`, `SBStream`, byte-order enums, and standard memory/cinttypes facilities.

## Integration Points
`SBData` is used by memory/value APIs and structured data conversion points where raw bytes must cross the SB boundary. It provides the stable public read semantics over LLDB's internal data extractor.

## Risks
Endianness and address-size settings must match the originating target or typed reads will be wrong. Several setters can share or take ownership of buffers, so lifetime semantics matter. Error detection based on offset advancement can miss cases where a zero-width or malformed read has ambiguous behavior.

## Test/Build Signals
Tests should cover all typed readers, out-of-bounds offsets, endian differences, address byte sizes, string reads, raw reads, append behavior, owned/unowned data setup, and array factory helpers.
