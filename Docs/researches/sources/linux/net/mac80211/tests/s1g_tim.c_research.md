# Research: sources/linux/net/mac80211/tests/s1g_tim.c

## Purpose
`s1g_tim.c` is a KUnit suite for S1G TIM partial virtual bitmap decoding through `ieee80211_s1g_check_tim()`. It covers block bitmap, single AID, and offset-length bitmap encodings in normal and inverse forms, based on IEEE80211-2024 Annex L examples, while noting that optional ADE mode is unsupported.

## Important APIs/data structures
- `MAX_AID` limits exhaustive checks to AIDs 1 through 128.
- `BC()` encodes the S1G TIM block control byte from encoding mode, inverse flag, and block offset.
- Helpers `tim_begin()`, `tim_end()`, `tim_push()`, `pvb_add_block_bitmap()`, `pvb_add_single_aid()`, and `pvb_add_olb()` build synthetic TIM IEs.
- `check_all_aids()` compares `ieee80211_s1g_check_tim()` against an expected bitmap for every AID in range.
- `fill_bitmap()` and `fill_bitmap_inverse()` prepare expected normal and inverse results.
- Six test cases cover block, single, OLB, inverse block, inverse single, and inverse OLB encodings.

## Control flow
Each test builds a TIM IE in a stack buffer, appends one encoded PVB segment, computes TIM length, fills an expected bitmap, dumps decoded bits to KUnit logs for diagnostics, and checks every AID. Normal tests mark only encoded AIDs as true; inverse tests mark all AIDs in the encoded range except the listed encoded AIDs.

## Dependencies
The suite depends on Linux IEEE 802.11 definitions, KUnit, KUnit test-bug helpers, bitmap helpers, and the `ieee80211_s1g_check_tim()` decoder available through included kernel headers.

## Integration points
The decoder under test is used by S1G station power-save/TIM handling to determine whether a given AID has buffered traffic. These tests provide focused regression coverage for encoded TIM parsing independent of a live S1G AP.

## Risks
Coverage is bounded to `MAX_AID` and selected Annex L-style examples; malformed encodings, multiple consecutive blocks with higher offsets, and ADE mode are not covered. Diagnostic dumping reads according to encoded lengths, so invalid synthetic buffers would risk confusing logs; current fixtures are controlled.

## Test/build signals
The suite registers as `mac80211-s1g-tim`. Passing tests indicate that normal and inverse S1G block, single-AID, and OLB encodings map to expected AID membership for the covered ranges.
