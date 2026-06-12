# Research: sources/linux/include/linux/ascii85.h

## Purpose
This header provides small inline helpers for encoding 32-bit values into ASCII85 text and calculating encoded length units.

## Important APIs and Data Structures
`ASCII85_BUFSZ` is six bytes, enough for five encoded characters plus a terminator. `ascii85_encode_len(long len)` returns `DIV_ROUND_UP(len, 4)`, the number of 32-bit groups needed for an input length. `ascii85_encode(u32 in, char *out)` returns `"z"` for a zero word or writes a five-character ASCII85 representation into `out`.

## Control Flow
Encoding checks the zero special case first. Nonzero words are converted by repeated modulo/divide by 85 from the end of the output buffer toward the front, with a null terminator placed at `out[5]`.

## Dependencies
It includes `linux/math.h` for `DIV_ROUND_UP` and `linux/types.h` for `u32`. Callers provide storage for nonzero outputs.

## Integration Points
The helper can be used by debug, firmware, or binary-to-text paths that need compact ASCII85 representation of 32-bit chunks.

## Risks
For nonzero input, `out` must point to at least `ASCII85_BUFSZ` bytes. The zero case returns a string literal and does not write `out`, so callers should not assume the returned pointer aliases their buffer. `ascii85_encode_len()` reports groups, not encoded byte count.

## Test and Build Signals
Build coverage is straightforward inline compilation. Unit-style checks should verify zero returns `"z"`, nonzero output is five printable ASCII85 characters plus terminator, and length rounding handles non-multiples of four.
