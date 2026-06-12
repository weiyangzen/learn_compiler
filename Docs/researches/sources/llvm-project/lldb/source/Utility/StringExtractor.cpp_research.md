# Research: sources/llvm-project/lldb/source/Utility/StringExtractor.cpp

## Purpose
Implements cursor-based extraction from packet/string data. It provides byte, integer, hex, name/value, and string decoding utilities used by protocol parsers.

## Important APIs/Data Structures
`StringExtractor` stores `m_packet` and cursor `m_index`. Key methods include `GetChar`, `DecodeHexU8`, `GetHexU8`, `GetHexU8Ex`, `GetU32/S32/U64/S64`, `GetHexMaxU32`, `GetHexMaxU64`, `ConsumeFront`, `GetHexBytes`, `GetHexBytesAvail`, `GetHexByteString`, fixed-length and terminator variants, `GetNameColonValue`, and `SkipSpaces`.

## Control Flow
Extraction methods advance `m_index` on success and often leave it unchanged or mark EOF on failure. Hex decoders parse two nibbles at a time. Max-width numeric readers support little-endian and big-endian hex nibble accumulation with overflow checks. Name/value parsing expects `name:value;`.

## Dependencies
Uses LLVM string helpers and C library parsing/classification routines.

## Integration Points
GDB remote packet parsing extends this class in `StringExtractorGDBRemote.cpp`. It is suitable for protocol payloads where sequential cursor movement is simpler than tokenization.

## Risks
Failure semantics vary by method: some set EOF, some return fail values without moving, and `GetNameColonValue` calls `fail()`. `GetHexByteStringTerminatedBy` checks the terminator after consuming a null-equivalent failure path, so caller expectations must match implementation behavior.

## Test/Build Signals
Tests should cover cursor advancement, EOF behavior, invalid hex pairs, endian hex max extraction, overflow, partial byte fills, name/value parsing, whitespace skipping, and fixed-length hex decoding.
