# Research: sources/linux/net/mac80211/rc80211_minstrel_ht.h

## Purpose

`rc80211_minstrel_ht.h` defines the shared data model, constants, fixed-point helpers, and exported helper prototypes for the minstrel HT/VHT rate-control implementation and its debugfs companion.

## Important APIs/Data Structures

- Fixed-point helpers `MINSTREL_FRAC()` and `MINSTREL_TRUNC()` use `MINSTREL_SCALE`.
- Group constants define HT, VHT, CCK, OFDM, and total group counts.
- `MI_RATE()`, `MI_RATE_IDX()`, and `MI_RATE_GROUP()` pack and unpack internal group/rate indexes.
- `struct minstrel_priv` stores global controller state, hardware pointer, retry/segment settings, update interval, legacy bitrate maps, and optional fixed debugfs rate.
- `struct mcs_group` describes group flags, stream count, duration shift, bandwidth, and rate durations.
- `struct minstrel_rate_stats` stores current/last/historical attempts and successes, filtered probability, retry counts, and retry-update state.
- `struct minstrel_ht_sta` stores per-station aggregate stats, best rates, timing overheads, sample buckets, supported bitmaps, and per-group stats.
- `minstrel_ht_add_sta_debugfs()` and `minstrel_ht_get_tp_avg()` are shared with the debugfs file.

## Control Flow

The header itself does not implement runtime control flow, but its structures shape minstrel operation. `minstrel_priv` is allocated per hardware rate controller, while `minstrel_ht_sta` is allocated per station. Group/rate packed indexes connect supported bitmaps, stats arrays, best-rate arrays, sample lists, debugfs reporting, and retry table programming.

## Dependencies

The header depends on Linux bitfield helpers and external mac80211 types referenced in function prototypes and struct members. It exposes `minstrel_mcs_groups`, `minstrel_cck_bitrates`, and `minstrel_ofdm_bitrates` defined in the C implementation for debugfs formatting.

## Integration Points

This header is included by the minstrel algorithm implementation and `rc80211_minstrel_ht_debugfs.c`. Its public helper prototypes allow debugfs to compute throughput averages and create station stat files without duplicating algorithm internals.

## Risks

Array-size constants must stay aligned with group construction in the C file; `BUILD_BUG_ON()` in the implementation checks the total group count. Packed rate indexes assume four bits for rate index and enough group bits for all groups. Changing stream count, group counts, or MCS rates requires coordinated updates to masks, arrays, sample logic, and debugfs formatting.

## Test/Build Signals

Build signals include compile-time group count checks, struct field users in both C files, and config-dependent debugfs fields. Useful validation includes building with debugfs on/off, checking packed rate round trips, ensuring per-group array bounds, and confirming debugfs can read all exported arrays and helper functions.
