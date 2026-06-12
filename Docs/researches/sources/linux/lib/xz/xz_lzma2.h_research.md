# Research: sources/linux/lib/xz/xz_lzma2.h

## Purpose
`xz_lzma2.h` defines the constants and small state-transition helpers used by the LZMA/LZMA2 decoder.

## Important APIs and Data Structures
- Range coder constants: `RC_SHIFT_BITS`, `RC_TOP_BITS`, `RC_TOP_VALUE`, `RC_BIT_MODEL_TOTAL_BITS`, `RC_BIT_MODEL_TOTAL`, and `RC_MOVE_BITS`.
- `enum lzma_state` encodes the recent symbol history used for probability model selection.
- Inline state helpers: `lzma_state_literal()`, `lzma_state_match()`, `lzma_state_long_rep()`, `lzma_state_short_rep()`, and `lzma_state_is_literal()`.
- Literal, length, distance, alignment, probability-total, and repeat-distance constants define the sizes of arrays in `struct lzma_dec`.
- `lzma_get_dist_state()` maps match length to a distance probability table index.

## Control Flow
This header has no standalone runtime loop, but its inline helpers update the LZMA state machine after each decoded symbol. The decoder uses these states to choose between literal, match, long-repeat, and short-repeat contexts. Constants determine how match lengths and distances are decoded from probability trees.

## Dependencies
The header depends on fixed-width integer and boolean types provided by the including environment through `xz_private.h` and related kernel headers.

## Integration Points
`xz_dec_lzma2.c` includes this header to size probability arrays, initialize the LZMA model, decode lengths and distances, and update symbol-history state. The values must match the LZMA format specification.

## Risks
- Any constant change alters bitstream interpretation and can corrupt decoded output.
- Probability array sizes must remain synchronized with `PROBS_TOTAL` and the structures in `xz_dec_lzma2.c`.
- State transition helpers are small but fundamental; incorrect transitions reduce compression-model correctness and break valid streams.

## Test/Build Signals
- Build should catch array-size mismatches in `xz_dec_lzma2.c`.
- Decoder tests should include streams with literals, normal matches, repeated matches, short repeats, all length classes, and large-distance matches to exercise these constants and helpers.
