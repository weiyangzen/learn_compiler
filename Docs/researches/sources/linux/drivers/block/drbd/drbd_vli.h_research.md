# Research: sources/linux/drivers/block/drbd/drbd_vli.h

## Purpose
`drbd_vli.h` implements the variable-length integer and bitstream primitives DRBD uses to compress bitmap run-length information. The header is self-contained and inline-heavy because it is performance-sensitive and designed to be embedded directly into callers.

## Important APIs/Data Structures
- VLI codec helpers:
  - `vli_decode_bits(u64 *out, const u64 in)`
  - `__vli_encode_bits(u64 *out, const u64 in)`
  - `vli_encode_bits(struct bitstream *bs, u64 in)`
- Bitstream cursor/data structures:
  - `struct bitstream_cursor` with current byte pointer and intra-byte bit offset.
  - `struct bitstream` with cursor, backing buffer, buffer length, and trailing padding bit count.
- Bitstream operations:
  - `bitstream_cursor_reset()`
  - `bitstream_cursor_advance()`
  - `bitstream_init()`
  - `bitstream_rewind()`
  - `bitstream_put_bits()`
  - `bitstream_get_bits()`
- Macro-generated VLI code table via `VLI_L_1_1()` and local `LEVEL(...)` expansions.

## Control Flow
- Encoding path:
  1. `__vli_encode_bits()` selects the first code-table level whose capacity covers the input run length.
  2. It emits the prefix plus adjusted payload bits into a `u64` code word.
  3. `vli_encode_bits()` stores that code into the target `bitstream` with `bitstream_put_bits()`.
- Decoding path:
  1. `vli_decode_bits()` inspects least-significant prefix bits of an input word.
  2. Once a matching level is found, it reconstructs the original integer by adding the per-level adjustment.
- Bitstream operations are little-endian by bit order and advance a mutable cursor while respecting buffer length and pad bits.

## Dependencies
- Uses kernel integer and error-code types such as `u64`, `u8`, `size_t`, `EINVAL`, `ENOBUFS`, and `EOVERFLOW`.
- Uses `memcpy`, `memset`, and `le64_to_cpu`.
- Does not depend on other DRBD-specific code despite the DRBD-specific compression motivation in the commentary.

## Integration Points
- The header is intended to be included by DRBD bitmap transfer logic that needs compact run-length encoding.
- The compressed bitstream representation is shaped around DRBD bitmap synchronization behavior described in the file comments: long set/unset runs, fallback to plaintext for noisy regions, and bounded code width.

## Risks
- The codec is defined in terms of bit-level little-endian layout; callers must match that exact convention on both encode and decode sides.
- `vli_decode_bits()` uses `BUG()` if the code table becomes inconsistent, so table corruption is treated as a fatal programmer error.
- `bitstream_get_bits()` and `bitstream_put_bits()` manipulate partial-byte boundaries manually; off-by-one errors here would silently corrupt compressed bitmap streams.
- The maximum encodable value is intentionally bounded; callers must handle `-EOVERFLOW` from very large inputs.

## Test/Build Signals
- Static-inline compilation is the first signal: the macro-generated code table and bit arithmetic must remain type-correct in all including translation units.
- Error returns (`-EINVAL`, `-ENOBUFS`, `-EOVERFLOW`) provide direct runtime signals for malformed input, insufficient output buffer space, or unsupported run lengths.
- The extensive explanatory comment acts as a specification surrogate; successful round-trip encode/decode behavior is the practical correctness signal for consumers.
