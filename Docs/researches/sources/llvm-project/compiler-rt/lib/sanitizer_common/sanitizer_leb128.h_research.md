# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_leb128.h

## Purpose
`sanitizer_leb128.h` implements header-only signed and unsigned LEB128 encoding/decoding helpers. Sanitizer components can compactly serialize integer values without depending on external libraries.

## Important APIs/Data Structures
The template functions are `EncodeSLEB128`, `DecodeSLEB128`, `EncodeULEB128`, and `DecodeULEB128`. They operate over caller-provided iterators and write/read through `[begin, end)`.

## Control Flow
Encoders emit 7-bit payload chunks with continuation bits until the value is fully represented or the output iterator reaches `end`. Decoders consume bytes until a byte without the high continuation bit appears, then sign-extend signed results when required.

## Dependencies
The header includes `sanitizer_common.h` and `sanitizer_internal_defs.h` for types, branch prediction macros, and sanitizer utilities.

## Integration Points
Any sanitizer serialization path can use these helpers for compact integer streams. The iterator-based API lets callers encode into buffers, vectors, or custom output sinks.

## Risks
Signed encoding assumes arithmetic right shift for signed values. Decoders return `begin` unchanged when input ends early, without an explicit error code, so callers must compare progress and bounds. Shift width assumptions are tuned for up to 64-bit values.

## Test/Build Signals
Tests should round-trip signed and unsigned values including `0`, boundary 7-bit transitions, negative SLEB values, maximum-width integers, truncated input, and too-small output buffers.
