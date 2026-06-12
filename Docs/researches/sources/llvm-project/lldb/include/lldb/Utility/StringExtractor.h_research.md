# Research: sources/llvm-project/lldb/include/lldb/Utility/StringExtractor.h

## Purpose
`StringExtractor` incrementally parses strings, especially protocol packets with hexadecimal-encoded data. It tracks a current index and exposes numeric, byte, and token extraction helpers.

## Important APIs/Data Structures
The class stores `std::string m_packet` and `uint64_t m_index`, with `UINT64_MAX` representing failure/EOF state. APIs include `Reset`, `IsGood`, `GetFilePos`, `SetFilePos`, `Clear`, `SkipSpaces`, `GetStringRef`, `Empty`, `GetBytesLeft`, `DecodeHexU8`, `GetHexU8`, `GetHexU8Ex`, `GetNameColonValue`, signed/unsigned integer getters, endian-aware `GetHexMaxU32/U64`, hex byte array/string extraction, `ConsumeFront`, `Peek`, and `fail`.

## Control Flow
Callers initialize a packet string, then consume it left to right. Each successful getter advances `m_index`; failures can set the index to the failure sentinel. Byte extraction helpers parse pairs of hex nibbles, and fixed/terminated variants stop according to length or terminator rules.

## Dependencies
The header depends on LLVM `ArrayRef` and `StringRef`, plus standard cstddef, cstdint, and string.

## Integration Points
`StringExtractorGDBRemote` derives from it for GDB remote response parsing. Other protocol and command parsing code can use it for compact cursor-based string decoding.

## Risks
The failure sentinel shares the same type as valid offsets, so all callers must check `IsGood`. Hex parsing must handle odd lengths, invalid characters, and endian selection consistently. `SetFilePos` takes a 32-bit index while storage is 64-bit, which is fine for packets but worth noting.

## Test/Build Signals
Tests should cover cursor movement, failure state, hex byte parsing, numeric bases, endian max extraction, name/value parsing, consume-front behavior, and boundary conditions at packet end.
