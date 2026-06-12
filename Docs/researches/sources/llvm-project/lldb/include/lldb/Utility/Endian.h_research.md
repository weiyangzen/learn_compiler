# Research: sources/llvm-project/lldb/include/lldb/Utility/Endian.h

## Purpose
`Endian.h` provides the minimal utility for detecting the host byte order and returning it as LLDB's `lldb::ByteOrder` enumeration.

## Important APIs/Data Structures
The header defines a small static `EndianTest` union in `lldb_private::endian` with a `uint32_t num` initialized to `0x01020304` and a byte array view. The primary API is `InlHostByteOrder()`, which inspects the first byte and returns `eByteOrderBig`, `eByteOrderLittle`, or `eByteOrderInvalid`.

## Control Flow
`InlHostByteOrder` branches on `endianTest.bytes[0]`. A leading `1` indicates big-endian storage, a leading `4` indicates little-endian storage, and any other value is treated as invalid.

## Dependencies
The file depends only on LLDB byte-order enumerations and `<cstdint>`.

## Integration Points
`DataExtractor`, `RegisterValue`, `Stream`, and other byte-oriented utilities use this host-order signal when deciding whether to swap target data, format values, or encode memory/register payloads.

## Risks
The implementation is intentionally simple, but it relies on static object initialization and ordinary byte aliasing through a union. Any platform with unusual endian layout would produce `eByteOrderInvalid`, which downstream code must handle.

## Test/Build Signals
Build coverage is mostly compile-time inclusion. Runtime tests that compare host byte order against LLVM or platform APIs can catch regressions. Failures would surface in broad byte decoding tests rather than this header alone.
