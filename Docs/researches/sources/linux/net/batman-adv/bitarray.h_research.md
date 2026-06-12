# Research: sources/linux/net/batman-adv/bitarray.h

## Purpose
Defines inline helpers and the exported receive-window update API for packet sequence bitmaps.

## Important APIs/data structures
`batadv_test_bit()` checks whether `curr_seqno` is represented in `seq_bits` relative to `last_seqno`. `batadv_set_bit()` safely marks a relative sequence index if it is within `BATADV_TQ_LOCAL_WINDOW_SIZE`. `batadv_bit_get_packet()` is declared for full window movement/reset behavior.

## Control flow
Inline helpers are defensive: `batadv_test_bit()` rejects future or too-old sequence numbers before calling `test_bit()`, while `batadv_set_bit()` ignores out-of-window indices. More complex shifting and reset decisions are delegated to `bitarray.c`.

## Dependencies
Includes Linux bit operations, compiler/type definitions, and `main.h` for batman-adv constants. The implementation depends on callers maintaining a meaningful latest sequence number alongside the bitmap.

## Integration points
Used wherever batman-adv needs a sliding duplicate or freshness window for sequence-numbered traffic. It provides cheap inline read/set operations on hot paths and a non-inline update function for heavier transitions.

## Risks
The helper contract assumes callers pass differences using the same sequence-number basis. Off-by-one or signed wrap mistakes outside the helper can produce false duplicate results. The inline setters intentionally do nothing for invalid positions, which can hide caller-side range bugs unless tests assert expected marks.

## Test/build signals
Compile verifies constant and Linux bitop availability. Tests should validate window membership around `last_seqno`, exact boundary values at zero and `BATADV_TQ_LOCAL_WINDOW_SIZE - 1`, and rejection of future sequence numbers.
