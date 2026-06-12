# Research: sources/llvm-project/lldb/unittests/Utility/StreamTest.cpp

## Purpose
Covers LLDB Stream and StreamString formatting behavior through unit tests, using StreamString as the concrete implementation and BinaryStreamTest to exercise binary output mode.

## Important APIs/Data Structures
StreamString, Stream, DumpAddress, DumpAddressRange, Stream::HighlightSettings, Stream::Flags, byte-order constants, raw ostream adapters, hex/raw byte emitters, ULEB128/SLEB128 emitters, shift operators, PutCStringColorHighlighted.

## Control Flow
The fixture writes to a StreamString, checks GetWrittenBytes and captured output, then clears the stream between cases. Tests move from address formatting and indentation to character/string output, hex serialization with explicit byte order, raw bytes, binary/non-binary LEB128 encodings, color highlighting, and bool streaming.

## Dependencies
Depends on lldb/Utility/StreamString.h, llvm/Support/FormatVariadic.h, and gtest. It relies on host byte order behavior but constrains expected output with explicit destination byte orders where relevant.

## Integration Points
Protects the formatting contract consumed by diagnostic output, command responses, memory/register dumping, and any LLDB component writing through Stream. Binary mode coverage is relevant to packet/data encoders that share Stream helpers.

## Risks
Pointer output is intentionally weakly asserted because exact pointer spelling is implementation-defined. PDP/mixed-endian cases document unimplemented behavior with disabled expectations, so regressions there may remain hidden. Timing is not involved, but host-endian assumptions can affect raw byte expectations.

## Test/Build Signals
Runs as part of LLDB utility gtests. Strong signals are exact string/byte comparisons, written-byte counts, and separate binary-stream fixtures for LEB128 behavior.
