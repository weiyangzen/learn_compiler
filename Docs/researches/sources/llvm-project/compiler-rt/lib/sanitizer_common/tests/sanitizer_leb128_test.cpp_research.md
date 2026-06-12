# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_leb128_test.cpp

## Purpose
This test validates signed and unsigned LEB128 encoding/decoding helpers across sanitizer integer widths.

## Important APIs/Data Structures
It uses typed tests over `u8`, `u16`, `u32`, and `u64`, plus `EncodeSLEB128`, `DecodeSLEB128`, `EncodeULEB128`, and `DecodeULEB128`. `BitsNeeded` computes expected encoded byte counts.

## Control Flow
Overflow tests constrain the buffer to one byte and ensure encode/decode stop at the end pointer. Regular tests generate 100 values per type, encode into a local buffer, compare the encoded length formula, decode, and verify value and pointer round-trip.

## Dependencies
The file depends on `sanitizer_leb128.h`, sanitizer common bit helpers, sanitizer internal definitions, `<type_traits>`, and GoogleTest.

## Integration Points
LEB128 helpers support compact sanitizer metadata serialization where exact byte counts and bounded buffers matter.

## Risks
The signed test computes expected widths from two's-complement-style magnitude handling; unusual integer assumptions could affect expectations. Buffer-end behavior is central to safety.

## Test/Build Signals
Passing confirms bounded LEB128 encode/decode round trips for core unsigned widths and their signed counterparts.
