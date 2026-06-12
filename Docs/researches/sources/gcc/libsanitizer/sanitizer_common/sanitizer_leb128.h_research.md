# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_leb128.h

## Purpose
This header implements signed and unsigned LEB128 encoding/decoding helpers for sanitizer-internal binary serialization.

## Important APIs/Data Structures
- `EncodeSLEB128`
- `DecodeSLEB128`
- `EncodeULEB128`
- `DecodeULEB128`
- Generic iterator-based interface `It begin, It end`

## Control Flow
- Encoders iteratively emit 7-bit chunks, setting the continuation bit when more bytes are needed
- `EncodeSLEB128` uses arithmetic right shift semantics and sign-bit checks to decide when encoding is complete
- Decoders accumulate 7-bit slices until a byte without the high continuation bit is seen
- Buffer exhaustion is handled by returning the current iterator without writing or reading further

## Dependencies
- `sanitizer_common.h`
- `sanitizer_internal_defs.h` for integer types and branch-prediction macros

## Integration Points
This is a generic serialization primitive for any sanitizer component that needs compact variable-length integer encoding without relying on external libraries.

## Risks
- `EncodeSLEB128` explicitly assumes arithmetic right shift for signed integers.
- Callers must check returned iterators to detect truncated buffers; the helpers do not raise errors themselves.

## Test/Build Signals
- Header-only implementation makes these routines easy to inline and reuse.
- The comments and `UNLIKELY(begin == end)` checks show bounded-buffer operation is an explicit design goal.
