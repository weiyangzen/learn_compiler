# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/utf.h

## Purpose

`utf.h` declares UTF-8 measurement, decoding, and encoding helpers used by the runtime for Unicode/default character processing.

## Important APIs/Data Structures

`UTF8FirstByteTable`, `maxUTF8Bytes`, `MeasureUTF8Bytes()`, `MeasurePreviousUTF8Bytes()`, `DecodeUTF8()`, and `EncodeUTF8()` are the key APIs.

## Control Flow

Callers inspect the first byte to determine sequence length, ensure the required bytes exist, decode payload bits to a `char32_t`, or encode a code point into a minimal UTF-8 byte sequence with enough output capacity.

## Dependencies

The header depends on common optional support and fixed-width types. The table is declared in an offload variable group so host/device builds can share it.

## Integration Points

Character conversion, formatted I/O, and string-processing runtime code include this API when handling UTF-8 and CHARACTER(KIND=4) values.

## Risks

Input intentionally accepts non-minimal sequences and extended encodings up to 32-bit payloads, beyond modern Unicode's 0x10FFFF limit. Callers must bound-check buffers before calling decode/encode helpers.

## Test/Build Signals

Build signals are table definition/linkage in the runtime. Tests should cover ASCII, multibyte sequences, backward measurement, invalid first bytes, truncated sequences, non-minimal input, and extended 32-bit values.
