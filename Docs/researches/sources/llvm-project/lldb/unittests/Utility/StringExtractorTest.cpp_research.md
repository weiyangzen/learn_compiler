# Research: sources/llvm-project/lldb/unittests/Utility/StringExtractorTest.cpp

## Purpose
Validates the generic StringExtractor cursor, hex decoding, byte extraction, name/value parsing, and endian-sensitive integer parsing behaviors.

## Important APIs/Data Structures
StringExtractor, DecodeHexU8, GetHexU8, GetHexBytes, GetHexBytesAvail, GetNameColonValue, GetHexMaxU32, GetHexMaxU64, Reset, Peek, IsGood, GetFilePos.

## Control Flow
The tests construct extractors over literal strings, perform reads, and assert both returned values and post-read state. Coverage progresses from initialization and one-byte hex decode to array extraction, failure fill values, name-colon-semicolon pairs, and little/big endian max-width integer parsing.

## Dependencies
Depends on lldb/Utility/StringExtractor.h, gtest, limits.h, and LLVM StringRef/MutableArrayRef types.

## Integration Points
StringExtractor is a foundational parser for remote packets and utility text encodings; these tests document how failures alter cursor state and EOF/good flags.

## Risks
Some behavior is explicitly noted as inconsistent, such as GetHexU8 with set_eof_on_fail false on empty input. Any cleanup of failure semantics must update many exact state assertions.

## Test/Build Signals
High-signal gtest coverage because each parsing call is paired with cursor, good-state, remaining-byte, and peek checks.
