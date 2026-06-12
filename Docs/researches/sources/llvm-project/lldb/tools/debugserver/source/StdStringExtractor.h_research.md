# Research: sources/llvm-project/lldb/tools/debugserver/source/StdStringExtractor.h

## Purpose

`StdStringExtractor.h` declares debugserver’s LLVM-free packet string extractor abstraction.

## Important APIs and Data Structures

- Class state consists of `std::string m_packet` and `uint64_t m_index`.
- Inline helpers include `IsGood`, `GetFilePos`, `SetFilePos`, `Clear`, `Empty`, `GetBytesLeft`, `GetStringRef`, `Peek`, and `GetString`.
- Public parsing APIs cover chars, hex bytes, signed/unsigned integers, endian-aware hex maxima, byte arrays, hex strings, and `name:value;` fields.

## Control Flow

Callers load a packet string, consume bytes and structured fields by advancing `m_index`, and test `IsGood` to detect EOF/error. `SetFilePos` allows explicit cursor repositioning for packet handlers that inspect then parse.

## Dependencies

Depends on `<cstdint>` and `<string>` only, intentionally avoiding LLVM headers.

## Integration Points

Included by debugserver packet parsing components that need a small `StringExtractor`-like API while remaining independent of the full LLDB utility library.

## Risks

The state model collapses EOF and parse failure into `UINT64_MAX`; code that ignores `IsGood` can silently continue with fail values. `SetFilePos` takes `uint32_t` despite `m_index` being `uint64_t`, which bounds explicit repositioning to 32-bit offsets.

## Test and Build Signals

Build signals are independent compilation in debugserver. Test signals are remote packet parser correctness, especially invalid hex, variable-length fields, and endian-sensitive register or address encodings.
