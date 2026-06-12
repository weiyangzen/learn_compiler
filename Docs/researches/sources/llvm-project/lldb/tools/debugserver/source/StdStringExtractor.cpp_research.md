# Research: sources/llvm-project/lldb/tools/debugserver/source/StdStringExtractor.cpp

## Purpose

`StdStringExtractor.cpp` implements a lightweight string cursor and numeric/hex decoder used by debugserver packet parsing without depending on LLVM support libraries.

## Important APIs and Data Structures

- `GetChar`, `DecodeHexU8`, `GetHexU8`, `GetHexU8Ex`, integer parsers, `GetHexMaxU32/U64`, hex byte extraction helpers, name-colon-value parsing, and `SkipSpaces`.
- Internal `xdigit_to_sint` handles ASCII hex conversion and returns `-1` on invalid input.
- EOF/error state is encoded by setting `m_index` to `UINT64_MAX`.

## Control Flow

Operations advance `m_index` only when parsing succeeds, except hard failures that set EOF. Hex byte decoders skip leading spaces, consume paired hex digits, and either return data or leave the cursor unchanged. Max-width hex parsers support big- and little-endian interpretations while bounding nibble count. Name/value parsing expects `name:value;` and moves past the semicolon.

## Dependencies

Depends only on the class declaration, C library conversion functions, character classification, and `<cstdlib>`.

## Integration Points

Used by debugserver remote-packet code as a local replacement for LLDB `StringExtractor`, preserving the debugserver constraint of avoiding LLVM linkage in this utility.

## Risks

Endian-specific nibble handling and EOF state are easy to misuse: callers must check `IsGood` and choose fail values carefully. `GetHexByteStringTerminatedBy` accepts a terminator only after a NUL byte termination pattern, which is stricter than arbitrary delimiter parsing.

## Test and Build Signals

Build signal is standalone compilation without LLVM dependencies. Runtime signals include correct parsing of gdb-remote packet fields, stable cursor positions on recoverable failures, and bounded failure for over-wide integer hex strings.
