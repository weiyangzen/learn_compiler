# Research: sources/llvm-project/lldb/unittests/Utility/DataExtractorTest.cpp

## Purpose
Tests binary reading from `DataExtractor`, including bitfields, peeking, C strings, uncommon address sizes, integer extraction, LEB128 decoding, and floating-point reads.

## Important APIs/Data Structures
Uses `DataExtractor`, `lldb::offset_t`, byte-order modes, address size, `GetMaxU64Bitfield`, `GetMaxS64Bitfield`, `PeekData`, `GetCStr`, `GetAddress`, `GetMaxU64`, `GetMaxS64`, unchecked variants, `GetSLEB128`, `GetULEB128`, `GetFloat`, and `GetDouble`.

## Control Flow
Tests repeatedly reset offsets, read from known byte arrays, and check both returned value and offset advancement. It covers unterminated C strings, end offsets, 2/5/7-byte addresses, sign extension, 63-bit LEB128 values, and unaligned float/double reads.

## Dependencies
Depends on `lldb/Utility/DataExtractor.h` and GTest.

## Integration Points
Central to LLDB binary parsing for object files, DWARF, registers, memory, and remote packets.

## Risks
Endian and offset handling are high-risk. `GetCStr` must not advance on failure. Tests assume IEEE-sized float/double and skip double-specific assertions when `sizeof(double) != 8`.

## Test/Build Signals
Part of `UtilityTests`; failures signal binary decoding, bounds, or offset regressions.
